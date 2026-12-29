## 1. Create a directory and generate certificates
Start Docker Desktop or Docker Engine. Run the following in a shell with docker compose and openssl available.


```bash
mkdir rabbitmq-dev
cd rabbitmq-dev
mkdir -m 700 certs

openssl req -x509 -newkey rsa:2048 -nodes -sha256 -days 365 \
  -keyout certs/ca.key -out certs/ca.crt -subj '/CN=RabbitMQ Dev CA' \
  -addext 'basicConstraints=critical,CA:TRUE' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign'

openssl req -new -newkey rsa:2048 -nodes \
  -keyout certs/server.key -out certs/server.csr -subj '/CN=localhost'

cat > certs/server.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:localhost,IP:127.0.0.1
EOF

openssl x509 -req -in certs/server.csr \
  -CA certs/ca.crt -CAkey certs/ca.key -CAcreateserial \
  -out certs/server.crt -days 90 -sha256 -extfile certs/server.ext

chmod 600 certs/ca.key
chmod 644 certs/ca.crt certs/server.crt certs/server.key
```
Keep certs/ at mode 700 so only your host user can traverse it. The server key is readable by RabbitMQ through its individual read-only mount. Your clients need only certs/ca.crt

## 2. Enable the MQTT plugin
Create a file named Dockerfile in rabbitmq-dev/. The official management image includes the management plugin. This adds MQTT at build time. Official RabbitMQ Docker image
```bash
FROM rabbitmq:4.4-management
RUN rabbitmq-plugins enable --offline rabbitmq_mqtt
```
Create .dockerignore and .gitignore, each with these two lines, to keep the generated credentials and certificates out of the build context and Git.
```text
.env
certs/
```

## 3. Configure RabbitMQ
Create rabbitmq.conf. The ssl_options section supplies the certificate for MQTT and AMQP. The management plugin has its own HTTPS settings. [RabbitMQ MQTT listener configuration · RabbitMQ management HTTPS configuration](https://www.rabbitmq.com/docs/management#https)

```text
listeners.tcp = none
listeners.ssl.default = 5671

mqtt.listeners.tcp = none
mqtt.listeners.ssl.default = 8883
mqtt.allow_anonymous = false

ssl_options.cacertfile = /etc/rabbitmq/tls/ca.crt
ssl_options.certfile = /etc/rabbitmq/tls/server.crt
ssl_options.keyfile = /etc/rabbitmq/tls/server.key
ssl_options.verify = verify_none
ssl_options.fail_if_no_peer_cert = false

management.ssl.port = 15671
management.ssl.cacertfile = /etc/rabbitmq/tls/ca.crt
management.ssl.certfile = /etc/rabbitmq/tls/server.crt
management.ssl.keyfile = /etc/rabbitmq/tls/server.key
```
verify_none is a broker-side setting. It lets clients connect without presenting a client certificate. The client still verifies the broker against ca.crt.

## 4. Start the broker
Create compose.yaml.
```yaml
services:
  rabbitmq:
    build: .
    hostname: rabbitmq
    environment:
      RABBITMQ_CONFIG_FILES: /etc/rabbitmq/conf.d
      RABBITMQ_DEFAULT_USER: dev
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_DEV_PASSWORD:?Set RABBITMQ_DEV_PASSWORD in .env}
    ports:
      - "127.0.0.1:8883:8883"
      - "127.0.0.1:5671:5671"
      - "127.0.0.1:15671:15671"
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
      - ./rabbitmq.conf:/etc/rabbitmq/conf.d/90-local.conf:ro
      - ./certs/ca.crt:/etc/rabbitmq/tls/ca.crt:ro
      - ./certs/server.crt:/etc/rabbitmq/tls/server.crt:ro
      - ./certs/server.key:/etc/rabbitmq/tls/server.key:ro

volumes:
  rabbitmq-data:
```
Generate the password once, then start RabbitMQ.
```bash
(umask 077; printf 'RABBITMQ_DEV_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env)
docker compose up -d --build
docker compose logs -f rabbitmq
```

Wait for startup to complete, then press Ctrl+C to exit the log view. The broker will keep running. Check that the plugin is active and the ports are listening.
```bash
docker compose exec rabbitmq rabbitmq-plugins list -e rabbitmq_mqtt
docker compose exec rabbitmq rabbitmq-diagnostics listeners
```
Expect [E*] next to rabbitmq_mqtt and TLS listeners on 8883, 5671, and 15671. The named volume preserves broker data and credentials. RabbitMQ applies the default username and password when it initializes a fresh data directory. [RabbitMQ configuration](https://www.rabbitmq.com/docs/configure)

## 5. Test MQTT publish and subscribe over TLS
Install the Mosquitto CLI tools if needed. On macOS, use brew install mosquitto. On Debian or Ubuntu, use sudo apt install mosquitto-clients. [Homebrew Mosquitto formula · Mosquitto subscriber documentation](https://mosquitto.org/man/mosquitto_sub-1.html)

In one terminal, from rabbitmq-dev/, start the subscriber.

```bash
. ./.env
mosquitto_sub -h 127.0.0.1 -p 8883 --cafile certs/ca.crt \
  -u dev -P "$RABBITMQ_DEV_PASSWORD" -t 'dev/test' -q 1 -C 1 -d
```
Once the subscriber shows SUBACK, publish from a second terminal in the same directory.
```bash
. ./.env
mosquitto_pub -h 127.0.0.1 -p 8883 --cafile certs/ca.crt \
  -u dev -P "$RABBITMQ_DEV_PASSWORD" -t 'dev/test' -q 1 \
  -m 'hello from RabbitMQ'
```
The subscriber should print hello from RabbitMQ and exit. Use the same host, port, CA file, and credentials in your application. For the [management UI](https://127.0.0.1:15671), use the same credentials and trust certs/ca.crt in your browser’s certificate store.
