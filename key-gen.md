## create JWT key file for mqtt-broker, sclab-db-agent, sclab-api

~~~bash
mkdir jwt
~~~

~~~bash
ssh-keygen -t rsa -b 4096 -m PEM -f ./jwt/jwtRS256.key
~~~

- empty passphrase - just press enter

~~~bash
openssl rsa -in ./jwt/jwtRS256.key -pubout -outform PEM -out ./jwt/jwtRS256.key.pub
~~~

## create SSL key file for mqtt-broker, sclab-db-agent

* If you have your own key file just use that key

~~~bash
mkdir cert
~~~

~~~bash
openssl genrsa -out ./cert/privkey.pem 2048
~~~

~~~bash
openssl req -new -sha256 -key ./cert/privkey.pem -out ./cert/csr.pem
~~~

~~~bash
openssl x509 -req -in ./cert/csr.pem -signkey ./cert/privkey.pem -out ./cert/cert.pem
~~~
