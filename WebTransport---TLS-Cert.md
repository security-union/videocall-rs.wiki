# local development and deployments

## WebTransport / dev mode defaults (see config file yew-ui/scripts/config.js)

Was having the issue that webtransport protocol wasn't being used with the dev mode of running videocall (via make up).   I took a look and it took me a long time to make it work as well.  Finally got it working!  I think we probably need to update some documentation and files.

1) by default, in docker/docker-compose.yaml webtransport is disabled.  So either edit this or when you run make up enable it.  i.e., WEBTRANSPORT_ENABLED=true make up.

## TLS Certs

2) I had a hard time getting my windows 11 based chrome browser to accept the webtransport TLS cert.   These were the necessary steps:

A)  The existing certificate (actix-api/certs/localhost.der) is not valid, it has 
No X509v3 Subject Alternative Name extension
Expired (Not After: June 24, 2024)
Missing SANs means Chrome WebTransport rejects it

so it needs to be recreated.   I've done so and checked it into my branch.  Alternatively, you could delete the existing actix-api/certs/localhost.der then run the updated launch script and it will create a new valid TLS cert for use with webtransport.

B)  Now the issue was with Chrome.   With WSL2, I have issues sharing my windows webcam with linux based chrome.  So I use the windows chrome instead.  I had the hardest time getting chrome to TRUST the SSL cert used with the webtransport TLS cert.  The magic is these 3 settings (I found all 3 were necessary):

```
--origin-to-force-quic-on=[127.0.0.1:4433](http://127.0.0.1:4433/)
--ignore-certificate-errors
--user-data-dir="C:\Temp\chrome-wt"
```

the last one just uses a new profile directory to ensure previously cached data isn't used.  

Without all 3 I'd see this error in my web console:   
```
Failed to establish a connection to https://127.0.0.1:4433/lobby/localhost/1: net::ERR_QUIC_PROTOCOL_ERROR.QUIC_TLS_CERTIFICATE_UNKNOWN
(TLS handshake failure (ENCRYPTION_HANDSHAKE) 
46: certificate unknown. 
SSLErrorStack:[....\third_party\boringssl\src\ssl\handshake.cc:298] error:1000007d:SSL routines:OPENSSL_internal:CERTIFICATE_VERIFY_FAILED).
```

This work (new cert in actix-api/certs/ and updated launch chrome script) can be found in github01/feature/webtransport-tls-support branch.   I think we'd want to validate this on mac and windows before we push it anywhere.

credit: @jboyd01