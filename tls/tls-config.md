# TLS Configuration Best Practices

## Minimum Requirements

- TLS 1.2+ only (disable TLS 1.0 and 1.1)
- Prefer TLS 1.3 when possible
- Use AEAD cipher suites (GCM, ChaCha20-Poly1305)
- Enable OCSP stapling
- Use 2048-bit+ RSA or P-256+ ECDSA certificates

## Recommended Cipher Suites

### TLS 1.3
```
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
TLS_AES_128_GCM_SHA256
```

### TLS 1.2
```
ECDHE-ECDSA-AES256-GCM-SHA384
ECDHE-RSA-AES256-GCM-SHA384
ECDHE-ECDSA-CHACHA20-POLY1305
ECDHE-RSA-CHACHA20-POLY1305
```

## Testing

```bash
# Test with OpenSSL
openssl s_client -connect example.com:443 -tls1_3

# Test with nmap
nmap --script ssl-enum-ciphers -p 443 example.com
```
