# DNS records, explained

Every subdomain points at GitHub Pages with one CNAME record.

## The records

At your DNS provider (Namecheap), **Advanced DNS**:

```
Type:  CNAME    Name: blog    Value: giocolieredev.github.io
Type:  CNAME    Name: cdn     Value: giocolieredev.github.io
Type:  CNAME    Name: status  Value: giocolieredev.github.io
Type:  CNAME    Name: link    Value: giocolieredev.github.io
Type:  CNAME    Name: bio     Value: giocolieredev.github.io
Type:  CNAME    Name: help    Value: giocolieredev.github.io
```

The apex `crii.me` uses four A records (already in place):

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

## After adding a record

- DNS propagation: minutes to a few hours
- GitHub auto-issues the HTTPS certificate: usually under an hour after the
  record resolves
- Until the certificate is ready, the site still serves — your browser may
  warn about it, which disappears once the cert lands
