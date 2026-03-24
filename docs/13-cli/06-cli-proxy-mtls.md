<div dir="rtl">

# Proxy و mTLS في CLI

## Proxy Configuration

### HTTP/HTTPS Proxy

```bash
# Basic proxy
bru run --env production \
  --proxy-url http://proxy.company.com:8080

# Authenticated proxy
bru run --env production \
  --proxy-url http://username:password@proxy.company.com:8080

# HTTPS proxy
bru run --env production \
  --proxy-url https://proxy.company.com:8443
```

### Environment Variables للـ Proxy

ممكن تعمله عن طريق environment variables:

```bash
export HTTP_PROXY=http://proxy.company.com:8080
export HTTPS_PROXY=http://proxy.company.com:8080
export NO_PROXY=localhost,internal.company.com

bru run --env production
```

### Bypass Proxy لـ Hosts معينة

```bash
bru run --env production \
  --proxy-url http://proxy.company.com:8080 \
  --no-proxy-hosts "localhost,192.168.1.0/24,*.internal.com"
```

---

## mTLS (Mutual TLS)

### Client Certificate Authentication

```bash
# PEM format
bru run --env production \
  --client-cert /certs/client.crt \
  --client-key /certs/client.key

# مع passphrase
bru run --env production \
  --client-cert /certs/client.crt \
  --client-key /certs/client.key \
  --client-key-passphrase $CERT_PASSPHRASE

# PKCS12 format
bru run --env production \
  --client-cert /certs/client.p12 \
  --client-cert-passphrase $P12_PASSWORD
```

---

### Custom CA Certificate

لو الـ server بيستخدم شهادة من CA مش معروف:

```bash
bru run --env production \
  --cacert /certs/company-ca.crt
```

---

### مثال متكامل

```bash
bru run \
  --env production \
  --proxy-url http://proxy.company.com:8080 \
  --cacert /certs/company-ca.crt \
  --client-cert /certs/api-client.crt \
  --client-key /certs/api-client.key \
  --reporter junit \
  --output results.xml \
  --bail \
  tests/
```

---

## خلاصة فصل CLI

| الحالة | الأمر |
|--------|-------|
| تشغيل بسيط | `bru run --env dev` |
| CI/CD | `bru run --env ci --reporter junit --output results.xml` |
| مع secrets | `--env-var "KEY=$VALUE"` |
| مع proxy | `--proxy-url http://proxy:8080` |
| مع mTLS | `--client-cert cert.crt --client-key key.key` |
| إيقاف عند فشل | `--bail` |
| تجاهل SSL | `--insecure` (dev only!) |

---

← [CI/CD Integration](05-ci-cd-integration.md) | [الفصل 14 - تكامل Git](../14-git-integration/README.md) →

</div>
