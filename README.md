# mta-sts.schulte-development.de

Hosts the [MTA-STS](https://datatracker.ietf.org/doc/html/rfc8461) policy for `schulte-development.de`
via GitHub Pages: <https://mta-sts.schulte-development.de/.well-known/mta-sts.txt>

The website itself lives in [SchulteDev/SchulteDev](https://github.com/SchulteDev/SchulteDev).

When changing `.well-known/mta-sts.txt`, also bump the `id` in the DNS TXT record `_mta-sts.schulte-development.de`.
