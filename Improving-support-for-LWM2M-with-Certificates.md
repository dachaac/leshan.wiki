# Specification links

* [Lightweight Machine to Machine Technical Specification: Core - 1.1.1 - 2019 06 17](http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/OMA-TS-LightweightM2M_Core-V1_1_1-20190617-A.pdf)
* [Lightweight Machine to Machine Technical Specification: Transport Bindings - 1.1.1 - 2019-06-17](http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/OMA-TS-LightweightM2M_Transport-V1_1_1-20190617-A.pdf)
* [Lightweight Machine to Machine Requirements - 1.1 – 10 Jul 2018](http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/OMA-RD-LightweightM2M-V1_1-20180710-A.pdf)
* [OMA LightweightM2M (LwM2M) Object and Resource Registry](http://www.openmobilealliance.org/wp/omna/lwm2m/lwm2mregistry.html)
* [EST over secure CoAP (EST-coaps)](https://datatracker.ietf.org/doc/draft-ietf-ace-coap-est/)
* [IEEE Std 802.1AR-2018: Secure Device Identity](https://1.ieee802.org/security/802-1ar/)
* [Device Certificate Creation Scripts](https://github.com/dachaac/device-certificate-scripts)

# Introduction

In order to make manufacturing the devices a bit easier, improve security level and to utilize security best practices LWM2M devices and LWM2M services should be developed and manufactured in a way that there are no secrets shared over connections. Often to solve this problem Public Key Infrastructure (PKI) is utilized and more precisely X.509 certificates.

LWM2M specification support three types of credentials Certificates, Raw public keys, and Pre-shared secrets. From these credential types the Certificates are of interest in here as that has possibility to keep private keys know only to party that generated it allowing them to be protected.

LWM2M defines Credentials as a Security Mode:
* 0: Pre-Shared Key mode
* 1: Raw Public Key mode
* 2: Certificate mode
* 3: NoSec mode
* 4: Certificate mode with EST

Interest in here are the modes 2 and 4. 

# Problem of Certificate security mode

Note: Text below is related to LWM2M Bootstrapping when bootstrap server writes security mode to the device. Initial device authentication to LWM2M bootstrapping are pre-defined during device manufacturing time and does not have limitations below.

When one looks deeper in Certificate Mode (2) it has some short-comings:
* 3rd party is generating private key and transmitting that over the wire
* X.509 certificate is stored as DER encoded which carries only one certificate and not the whole chain

It is quite often the case that there are more than two certificates in PKIX validation chain: Root CA, Intermediate CA and End-Entity Certificate (device certificate). It is possible that there could be more than one Intermediate CA before End-Entity Certificate. When device certificate for the device is provided by the server to device as DER encoded it can only carry one certificate. Eg. requiring that there cannot be Intermediate CA's (or all of those need to be pre-registered in server side which is not recommended).

Certificate mode with EST (4) do not have these problems as it uses EST protocol to transmit Certificate Signing Request (CSR) from client to EST service and also supports delivering multiple CA certificates.

# Endpoint Client Name

Core specificateion (7.3.1. Endpoint Client Name) states:

> The Endpoint Client Name is a string. URIs and URNs are RECOMMENDED formats for this identifier. The Endpoint
Client Name identifier MUST be unique at the server or servers it is being used with. Note that the Endpoint Client Name
is unauthenticated and can be set to arbitrary value by a misconfigured or malicious client and hence MUST NOT be used
alone for any decision making without prior matching the Endpoint Client Name against the identifier used with the
security protocol protecting LwM2M communication. This parameter MAY be omitted when the security protocol
provides to the server an authenticated identifier that is identical to this parameter. 

Then gives further examples like:
> * UUID URN: Identify a device using a Universally Unique IDentifier (UUID). The UUID specifies a valid, hex digit character string as defined in [RFC4122]. The format of the URN is ``urn:uuid:########-####-####-####-############``
> * OPS URN: Identify a device using the format ``<OUI> "-" <ProductClass> "-" <SerialNumber>`` as defined in Section 3.4.4 of [TR-069]. The format of the URN is ``urn:dev:ops:<OUI> "-" <ProductClass> "-" <SerialNumber>``.

# Different Certificates

There are four types of certificates that are used:
* Initial device certificate issued by device manufacturer
* Device certificates issued by LWM2M Service (thru EST or provided in Security Object during bootstrapping)
* Bootstrapping server's certificate and its issuers
* LWM2M server's certificate and its issuers

## Initial Device Certificate

This is in domain of device manufacturer and LWM2M does not give exact guideline how they should be done but there are some references in specifications what are expected.

In Transport Specification (5.2.3. Elliptic Curves) it is stated that Elliptic Curve keys are used and that secp256r1 should be supported (NIST P-256) and also specified that at least 256 bits should be used.

Transport Specification (5.2.6. Endpoint Client Name) states following:
> This specification recommends, but does not mandate, transmission of the endpoint client name in the BootstrapRequest and in the Register message. Since the endpoint client name is not authenticated at the application layer the
LwM2M Server MUST compare the received endpoint client name identifier with the identifier used at the TLS/DTLS
handshake. This comparison may either be an equality match or may involve a dedicated lookup table to ensure that
LwM2M Clients cannot intentionally or due to misconfiguration impersonate other LwM2M Clients. The LwM2M Server
MUST respond with a "4.00 Bad Request" to the LwM2M Client if these fields do not match.

But then in Core Specification (6.1.3.3. Client Initiated Bootstrap) it states following:
> The LwM2M Client sends a "Bootstrap-Request" operation to LwM2M Bootstrap-Server URI, which has been preprovisioned. When requesting the bootstrap, the LwM2M Client SHOULD send the LwM2M Client's "Endpoint Client Name" as a parameter to allow the LwM2M Bootstrap-Server to provision the proper bootstrap information for the LwM2M Client. The LwM2M Client MAY omit "Endpoint Client Name" if it is equal to the identifier utilized in the security protocol.

This gives flexibility for manufacturer to issue different kind of X.509 initial device certificates.

CoAP-EST specification states following:

> The authentication of the EST-coaps client MUST be with a client certificate in the DTLS handshake.  This can either be
> * a previously issued client certificate (e.g., an existing certificate issued by the EST CA); this could be a common case for simple re-enrollment of clients.
> * a previously installed certificate (e.g., manufacturer IDevID [ieee802.1ar] or a certificate issued by some other party). IDevID's are expected to have a very long life, as long as the device, but under some conditions could expire.  In that case, the server MAY authenticate a client certificate against its trust store although the certificate is expired (Section 10).

This gives hint on IDevID as specified in IEEE Secure Device Identity standard.

Usage of IDevID allows also other use cases where it could be used and it also seems to be specified as a method for Initial Device Authentication in other protocols and as being a standard it itself brings added value and confidence that it should be a good way to do things.

When checking whether IDevID is compatible in LWM2M then the first answer is yes it is but requires a bit more support from LWM2M service side.

## Device certificates issued by LWM2M Service

In section [Initial Device Certificate](#initial-device-certificate) it was noted that IEEE Secure Device Identity could be viable standard option for Initial Device Authentication to LWM2M Bootstrapping service.

When certificate is issued by LWM2M Service (or by EST service) it can change the details of certificate for its liking.

One change that could be of interest is to update Subject DN in certificate to include dev-urn form of Endpoint Client Name. In IEEE Secure Device Identity Subject DN it is in form "CN=<product>/serialNumber=P1234567,...". This could simplify the LWM2M Server implementation so it can do simple matcher between Subject DN's CN field vs. Endpoint Client Name.

EST Specification (4.2.1. Simple Enrollment of Clients) states:
> If the EST client authenticated using a previously installed certificate issued by a third-party CA (see Section 2.2.1), the client MAY include the ChangeSubjectName attribute, as defined in [RFC6402], in the CSR to request that the subjectName and SubjectAltName be changed in the new certificate.

This brings interesting option of making CSR with ChangeSubjectName and setting to update Subject DN to match Endpoint Client Name in dev-urn form as recommended by LWM2M specifications (OR by just setting it to CN field with dev-urn).

But in order to allow such change happen the change must be authenticated AND authorized.

In order for LWM2M Service (or by EST service) to issue certificate there must be Intermediate CA (or Root CA) under LWM2M Service's control that allows (automated) issuance of LWM2M service specific device certificates.

Only certificates issued by LWM2M Service's Root CA should be trusted by LWM2M Server to make security configuration for LWM2M Server simple. This also enables same service specific device certificate to be used for other protocols than LWM2M in service provider's suite of protocols with same simple rules. This switching from manufacturer specific device certificate to service specific device certificate enables service provider to limit manufacturer influence only to bootstrapping phase.

As an example if device first connects to LWM2M service then it could be configured to connect to MQTT service with exactly same credentials and it could implicitly be trusted to connect as service specific device certificate is trusted and is guaranteed to have unique identity.

If device is in EST security mode it will need to connect back to EST server for re-issuance before previously issued certificate expires.

If device is in Certificate security mode it will need to perform again LWM2M bootstrapping sequence.

## Bootstrapping server's certificate and its issuers

Root CA for bootstrapping server needs to be known by device before device is making connection so that it can be verified.

When device connects to LWM2M Bootstrap server using (D)TLS bootstrap server is sending its own TLS Server Certificate AND Intermediate CA certificates. Root CA is not sent as it needs to be know by client.

In order for device to know Bootstrapping Root CA:
- it could be part for firmware image
- it could be programmed during device manufacturing
- ít could be configured in the field for the device

As EST service is on same CoAP service as LWM2M, Bootstrapping Root CA is also used to verify CoAP-EST service connection.

Bootstrapping Root CA MUST be very long term certificate so that if devices reconnect later on back to bootstrapping service they can still verify its authenticity.

## LWM2M server's certificate and its issuers

During LWM2M Bootstrapping phase it is possible to specify what Root CA should be used to verify LWM2M Server certificate or even actual LWM2M Server Certificate. Thou probably the Root CA would be better to be configured so that renewing LWM2M Server certificate would be a bit easier process as Root CA's change less often.

When using EST security mode also EST server can provide additional Root CA's that should be trusted.

It is possible to change LWM2M Server Certificate to under different Root CA as if there is failure in verification device will connect back to LWM2M Bootstrapping server.

Should the LWM2M server certificate expire device will connect back to LWM2M Bootstrapping server.

If LWM2M sever's certificate is renewed AND if whole LWM2M Server certificate was specified in Security Object device will connect back to LWM2M Bootstrapping server to get new LWM2M Server Certificate.

If LWM2M server's certificate is renewed AND Root CA was specified in Security Object (or other trust anchor store) device will just make fresh connection (especially if re-keyed) and continue using LWM2M server without a need to do again LWM2M Bootsrapping.

# Device authentication and authorization

In LWM2M CoAP-DTSL connection from device during LWM2M bootstrapping is terminated on LWM2M Bootstrapping server. This is important aspect when considering who is authenticating and providing authorization. CoAP-EST specification supports this mode (6. HTTPS-CoAPS Registrar) but requires that CoAP service must be able to authenticate and authorize the request.

When device is connecting with previously issued certificate (eg. for renewing certificate) this is easy as identifiers would be exactly the same and can be trusted.

But when doing initial authentication this gets more complicated. Different device manufacturers will most likely create different kind of certificates AND they are issued under different Root CA's (their own Private Root CA most likely).

This requires that different Manufacturer Root CA's are pre-registered to LWM2M Bootstrap service AND to CoAP-EST service (both within same LWM2M Bootstrap server).

Once registered devices manufacturer by those manufacturers can be authenticated but not authorized.

Problem with authorization is that Subject DN form different manufacturers could theoretically be exactly the same causing a name collision. LWM2M Server wants to have unique Endpoint Client Name for each connected device.

LWM2M Bootstrap phase is missing operation to set Endpoint Client Name from service side which would be quite ideal for this.

If manufacturer would be producing IEEE Secure Device Identity based certificate AND issued by Manufacturer's Private Root CA there is simple rule based solution for this uniqueness problem.

In dev-urn specification there is form ``urn:dev:ops:<OUI> "-" <ProductClass> "-" <SerialNumber>``. Where OUI is [Enterprise OID](http://www.iana.org/assignments/enterprise-numbers) that is a registry where manufacturer can register themselves to get globally unique ID for themselves. Now ProductClass would be Subject DN's CN field textual value and SerialNumber in serialNumber OID in subject DN. LWM2M service could know Enterprise OID when Manufacturer's Root CA was registered.

When device first connects to LWM2M Bootstrapping service and if device provides Endpoind Client name in urn:dev:ops form then it could be compared against Initial Device Certificate's details. If they match then we have unique identifier for the device. At the end of bootstrapping sequence urn:dev:ops form device would be stored in device registry.

If device was set for EST security mode and after receiving Bootstrap-Finish message device will connect to CoAP-EST Service on same LWM2M Bootstrap server. CoAP-EST service will need to have access to same device registry and validation rules for certificate so that it can then make authorization decision for certificate issuance and it also needs to verify that CSR is valid and matches the device registry details. Once CoAP-EST service has approved the operation it then would connect to actual EST server and act as Registration Authority (RA) to request certificate issuance for client device.
