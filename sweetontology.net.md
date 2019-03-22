The Apache settings to dispatch requests against `http://sweetontology.net` are described below.

**Status** 2017-12-12
- [x] Semantic serializations (https://github.com/ESIPFed/sweet/issues/51)
- [ ] HTML dispatch (https://github.com/ESIPFed/sweet/issues/70)

----
## COR-enabled dispatch of requests against `http://sweetontology.net`

The Apache settings for purposes of resolving requests against `sweetontology.net` via COR are captured in `/etc/httpd/conf.d/sweetontology.conf` on the same ESIP AWS instance where the COR is deployed:

```apache
<VirtualHost *:80>
    ServerName sweetontology.net
    DocumentRoot "/var/www/html/sweetontology.net"
    AliasMatch "/?" "/var/www/html/sweetontology.net/index.html"

    RewriteEngine  On
    RewriteRule    ^/ont ^/ont/.* [L,R=404]
    RewriteRule    /(.+) http://cor.esipfed.org/ont/api/v0/ont?iri=http://sweetontology.net/$1 [P,QSA,NE,L]
</VirtualHost>
```

**Explanation**

- As a placeholder, I created `/var/www/html/sweetontology.net/index.html` and set a corresponding alias for resolution of the domain name itself, http://sweetontology.net. 

    > Such base name request could be used to provide general information about SWEET, etc. Or a simple redirect can also be indicated.

- Because of the subsequent rule, to avoid confusion in case of requests to `http://sweetontology.net/ont` or `http://sweetontology.net/ont/*` (`/ont` is where COR is deployed on `cor.esipfed.org`), I set a rule to simply respond with 404. Without this rule, this `/ont/*` request would be processed by the subsequent rule, resulting in some unintended partial dispatch by the COR, which should simply be avoided.

- Then comes the key rule for the transparent resolution of `http://sweetontology.net/<NAME>` via `http://cor.esipfed.org/ont/api/v0/ont?iri=http://sweetontology.net/<NAME>`. The flags here mean:
  - [`P`](https://httpd.apache.org/docs/2.4/rewrite/flags.html#flag_p): Proxy resolution.
  - [`QSA`](https://httpd.apache.org/docs/2.4/rewrite/flags.html#flag_qsa): Allows to append any query string to the `iri=...` indicated for the resolution. This allows to resolve a particular desired format via the `format` parameter (eg., http://sweetontology.net/stateEnergyFlux?format=rdf, or, similarly, a particular version (eg., http://sweetontology.net/stateEnergyFlux?version=YYYYMMDDTHHMMSS`.
  - [`NE`](https://httpd.apache.org/docs/2.4/rewrite/flags.html#flag_ne): No escape of characters like `?`, `&`.
  - [`L`](https://httpd.apache.org/docs/2.4/rewrite/flags.html#flag_l): Last rule to be applied.
