## A. Prerequisite
You need to have OpenSSL installed.

## B. Generate a certificate
In a terminal, do the following commmands (you can simply press "return" on any question):

```bash
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr
openssl x509 -req -days 3650 -in server.csr -signkey server.key -out server.crt
openssl x509 -in server.crt -out server.pem
```

This should create 4 files named [server.crt, server.csr, server.key, server.pem]

Note: The certificate file names must be *server*.

## C. Add the certificate
It is necessary to add the certificate to the shotgun server in order for the server to use it.

- Set the TANK_DESKTOP_CERTIFICATE environment variable to the path where the 4 files created in step B resides.

Example:
```bash
export TANK_DESKTOP_CERTIFICATE=/home/user/keys
```
