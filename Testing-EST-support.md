# Introduction

In order to test out EST support there needs to be some test infra available.

# Setting up EST service

Please note that libest is not production quality solution for providing EST service. It is only suitable for testing out the protocol nothing more.

## Building libest

Cisco's libest provides example implementation for EST server and for CoAP-EST.

### Simple setup for Leshan testing

Contents of build-libest.sh:
```bash
#!/bin/bash
set -eux

echo "* Checking out libest with modifications for leshan testing..."
git clone -b leshan https://github.com/dachaac/libest.git

echo "* Building libest..."
cd libest
./configure --disable-safec
make
make install DESTDIR=$(realpath ../libest-dist)
cd ..
echo "* Done"

echo "* Copying default configs..."
mkdir libest-dist/usr/local/est/etc
cp libest/example/server/passwd.srpv libest-dist/usr/local/est/etc/
```

### Compiling with CoAP support

Cisco's has made some changes to libcoap making compiling it a bit awkward those are available now in git repo to make life a bit easier.

Contents of build-libest-with-coap.sh:
```bash
#!/bin/bash
set -eux

echo "* Checking out libcoap with Cisco's CoAP patches..."
git clone -b cisco-v4.2.0-rc3 https://github.com/dachaac/libcoap.git

echo "* Building libcoap with cisco's modifications enabled..."
cd libcoap/
./autogen.sh
./configure --disable-documentation --with-openssl --with-cisco
make
make install DESTDIR=$(realpath ../libcoap-cisco-dist)
cd ..

echo "* Checking out libest with modifications for leshan testing..."
git clone -b leshan https://github.com/dachaac/libest.git

echo "* Building libest..."
cd libest
./configure --with-libcoap-dir=$(realpath ../libcoap-cisco-dist)/usr/local/ --disable-safec
make
make install DESTDIR=$(realpath ../libest-dist)
cd ..
echo "* Done"

echo "* Copying default configs..."
mkdir libest-dist/usr/local/est/etc
cp libest/example/server/passwd.srpv libest-dist/usr/local/est/etc/
```

CoAP server is functional but that is not actually needed with Leshan as standard HTTPS EST should be used. CoAP server was used during implementation to verify that it is functionally equivalent vs. Leshan's CoAP-EST<->EST proxy.

### Starting estserver

After this build binaries can be found from `libest-dist` directory.

To start `estserver` binary from `libest-dist` folder one can utilize `LD_LIBRARY_PATH` or install them in system somewhere where it can be found (change `DESTDIR` above and install as root).

```bash
LD_LIBRARY_PATH=$(realpath libest-dist/usr/local/est/lib/) libest-dist/usr/local/est/bin/estserver --help
```

### Debugging TLS

If you want to debug with `wireshark` set `SSLKEYLOGFILE` environment variable to define SSL key log file and configure that in `wireshark`.

## Setting up test CA's

Contents of setup-certificates.sh:
```bash
#!/bin/bash
set -eux
git clone -b leshan https://github.com/dachaac/device-certificate-scripts
cd device-certificate-scripts
cd manufacturer-ca
./create-manufacturer-ca.sh
cd ..
cd service-ca
./create-service-ca.sh
cd ..
./leshan-setup-certs.sh
cd ..
```

## Starting libest

Contents of start-libest.sh:
```bash
#!/bin/bash
set -eux

export EST_TRUSTED_CERTS=../../device-certificate-scripts/leshan-server-trust-store.pem
export EST_CACERTS_RESP=../../device-certificate-scripts/est-ca/cacerts.pem
export EST_OPENSSL_CACONFIG=../../device-certificate-scripts/est-ca/openssl.cnf
export EST_CSR_ATTR="MGwGBysGAQEBARYwIgYDiDcBMRsTGVBhcnNlIFNFVCBhcyAyLjk5OS4xIGRhdGEwJwYDiDcCMSAGA4g3AxMZUGFyc2UgU0VUIGFzIDIuOTk5LjIgZGF0YQYJKyQDAwIIAQELBglghkgBZQMEAgI="

export TLS_SERVER_CERT=../../device-certificate-scripts/leshan-server-bundle.crt
export TLS_SERVER_KEY=../../device-certificate-scripts/leshan-server-key.pem.nopassword

export SRP_FILE=../../libest-dist/usr/local/est/etc/passwd.srpv

# export SSLKEYLOGFILE=./libest-ssl-key.log

echo "Starting libest is on https://localhost:8085/ ..."
cd device-certificate-scripts/est-ca
LD_LIBRARY_PATH=$(realpath ../../libest-dist/usr/local/est/lib/) ../../libest-dist/usr/local/est/bin/estserver -c ${TLS_SERVER_CERT} -k ${TLS_SERVER_KEY} -r estrealm --srp ${SRP_FILE} -v
```

Verify that it works:
```bash
curl --cacert device-certificate-scripts/leshan-server-trust-store.pem -o cacerts.p7 https://localhost:8085/.well-known/est/cacerts
openssl base64 -d -in cacerts.p7 | openssl pkcs7 -inform DER -outform PEM -print_certs -out cacerts.pem
cat cacerts.pem
```

And it should give show one root CA certificate (Service Root CA) and one intermediate CA certificate (Devices CA).

More or less example commands in http://www.testrfc7030.com/ can be executed on `localhost:8085`.

# Starting Leshan

## Building leshan

Contents of build-leshan.sh:
```bash
#!/bin/bash
set -eux

echo "* Checking out est-support branch for leshan..."
git clone -b est-support https://github.com/dachaac/leshan.git

echo "* Building leshan..."
cd leshan
mvn clean package
cd ..

echo "Making symlinks..."
ln -sf leshan/leshan-bsserver-demo/target/leshan-bsserver-demo-2.0.0-SNAPSHOT-jar-with-dependencies.jar
ln -sf leshan/leshan-server-demo/target/leshan-server-demo-2.0.0-SNAPSHOT-jar-with-dependencies.jar
ln -sf leshan/leshan-client-demo/target/leshan-client-demo-2.0.0-SNAPSHOT-jar-with-dependencies.jar

echo "Done."
```

## LWM2M Boostrap server

Contents of start-leshan-bsserver.sh:
```bash
#!/bin/bash
set -eux

gnome-terminal --tab -t "Leshan bootstrap server" -- java \
	-jar leshan-bsserver-demo-2.0.0-SNAPSHOT-jar-with-dependencies.jar \
	--coapport 5683 \
	--coapsport 5684 \
	--webport 8080 \
	-cert \
	device-certificate-scripts/leshan-bsserver-bundle.crt \
	-prik \
	device-certificate-scripts/leshan-bsserver-key.pkcs8.nopassword \
	-truststore \
	file://$(realpath device-certificate-scripts/leshan-bsserver-trust-store.p12)#70617373776f7264# \
	-est-server \
	https://localhost:8085/.well-known/est/ \
	-est-user \
	estuser \
	-est-pass \
	estpwd \
	-est-truststore \
	file://$(realpath device-certificate-scripts/leshan-bsserver-trust-store.p12)#70617373776f7264#
```

## Configuring test client to LWM2M Boostrap server

With web browser go to address: http://0.0.0.0:8080/

- Click on "Add new client security configuration"
- Enter:
  - Client endpoint: urn:dev:ops:32473-IoTDevice-K1234567
- On tab "LWM2M Server":
- Enter:
  - LWM2M Server URL: coaps://localhost:55684
  - Security mode: X.509 Certificate with EST
  - Server certificate:
    - <copy contents of device-certificate-scripts/leshan-server.der.hex>
  - Certificate usage: domain issued certificate
- On tab "LWM2M Bootstrap Server":
- Enter:
  - Security mode: X.509 Certificate
  - Client Certificate:
    - <copy contents of device-certificate-scripts/leshan-client-initial-devurn.der.hex>
  - Client private key:
    - <copy contents of device-certificate-scripts/leshan-client-initial-devurn.pkcs8.hex>
- Click on "Create"

## LWM2M server

Contents of start-leshan-server.sh:
```bash
#!/bin/bash
set -eux

gnome-terminal --tab -t "Leshan server" -- java \
	-jar leshan-server-demo-2.0.0-SNAPSHOT-jar-with-dependencies.jar \
	-lp \
	55683 \
	-lh \
	localhost \
	-slp \
	55684 \
	-slh \
	localhost \
	-wp \
	9090 \
	-ks \
	device-certificate-scripts/leshan-server.p12 \
	-kst \
	pkcs12 \
	-ksp \
	password \
	-ksa \
	leshan-server \
	-keypass \
	password \
	-truststore \
	file://$(realpath device-certificate-scripts/leshan-server-trust-store.p12)#70617373776f7264#
```

## Configuring test client to LWM2M Server

With web browser go to address: http://localhost:9090/

Go to *Security* section.

- Click on "Add new client security configuration"
- Enter:
  - Client endpoint: urn:dev:ops:32473-IoTDevice-K1234567
  - Security mode: X.509 Certificate with EST
- Click on "Create"

## Start LWM2M Client

Contents of start-leshan-client.sh:
```bash
#!/bin/bash
set -eux

gnome-terminal --tab -t "Leshan client" -- java \
	-jar leshan-client-demo-2.0.0-SNAPSHOT-jar-with-dependencies.jar \
	-b \
	-u \
	localhost \
	-scert \
	device-certificate-scripts/leshan-bsserver.crt \
	-n \
	urn:dev:ops:32473-IoTDevice-K1234567 \
	-ccert \
	device-certificate-scripts/leshan-client-initial-devurn-bundle.crt \
	-cprik \
	device-certificate-scripts/leshan-client-initial-devurn.pkcs8.nopassword \
	-truststore \
	file://$(realpath device-certificate-scripts/leshan-client-trust-store.p12)#70617373776f7264#
```

If servers were configured before this point then client should go thru following sequence:
- Connect to LWM2M Bootstrap server
- Receive configuration from LWM2M Bootstrap server
- Connect to CoAP-EST server in LWM2M Bootstrap server
  - Which will proxy requests to libest service
- Connect to LWM2M Server with new certificate from EST CA
- In LWM2M Server's webui client should be listed in clients list

# Testing IEEE Secure Device Identity support

IEEE Secure Device Identity support requires that organization does possesses Enteprise ID.

Enteprise ID is used to form endpoint name matcher:
`urn:dev:ops:<Enterprise ID>-<CN>-<SerialNumber>`

Client is expected to use same endpoint name form when connecting to the LWM2M bootstrap server and to LWM2M server.

Example scripts above changes only in a way that instead of using devurn of certificates IDevID will be used.

For launching client with IDevID:
```bash
#!/bin/bash
set -eux

gnome-terminal --tab -t "Leshan client" -- java \
	-jar leshan-client-demo-2.0.0-SNAPSHOT-jar-with-dependencies.jar \
	-b \
	-u \
	localhost \
	-scert \
	device-certificate-scripts/leshan-bsserver.crt \
	-n \
	urn:dev:ops:32473-IoTDevice-K1234567 \
	-ccert \
	device-certificate-scripts/leshan-client-initial-IDevID-bundle.crt \
	-cprik \
	device-certificate-scripts/leshan-client-initial-IDevID.pkcs8.nopassword \
	-truststore \
	file://$(realpath device-certificate-scripts/leshan-client-trust-store.p12)#70617373776f7264#
```

When configuring client security settings in web UI same endpoint name is used as in examples.