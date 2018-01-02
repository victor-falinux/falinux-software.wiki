all: rsa ssl

rsa: bin/ bin/rsa-encrypt bin/rsa-decrypt

ssl: bin/ bin/ssl-server bin/ssl-client

bin/:
	mkdir -p bin

bin/rsa-encrypt: src/rsa-encrypt.c
	gcc src/rsa-encrypt.c -lssl -lcrypto -o bin/rsa-encrypt

bin/rsa-decrypt: src/rsa-decrypt.c
	gcc src/rsa-decrypt.c -lssl -lcrypto -o bin/rsa-decrypt

bin/ssl-server: src/ssl-server.c
	gcc src/ssl-server.c -lssl -lcrypto -o bin/ssl-server

bin/ssl-client: src/ssl-client.c
	gcc src/ssl-client.c -lssl -lcrypto -o bin/ssl-client

key: rsa-key ssl-key

rsa-key: key/key.pem key/key.pub.pem

ssl-key: key/localhost.key key/localhost.crt

key/:
	mkdir -p key

key/key.pem: key/
	openssl genrsa -out key/key.pem

key/key.pub.pem: key/key.pem
	openssl rsa -in key/key.pem -out key/key.pub.pem -RSAPublicKey_out

key/localhost.key: key/
	openssl genrsa -out key/localhost.key

key/localhost.crt: key/localhost.key
	openssl req -new -key key/localhost.key -x509 -out key/localhost.crt

clean:
	rm -rf bin key
