# Time it — privacy policy and support

The public privacy policy and support pages for the Time it iPhone app, served with GitHub Pages.

## Domain

The site is served at https://timeit.ae. The old address, `1mposer.github.io/time-it-site`, redirects to it.

- **Registrar:** AEserver (my.aeserver.com). Registered on 19 December 2026. Renewal is due on 19 December 2027, at AED 145 each year. Auto Renew is on.
- **DNS:** managed at AEserver, on the registrar's own nameservers.
  - Four `A` records for `timeit.ae`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. These are the GitHub Pages servers.
  - One `CNAME` record: `www.timeit.ae` points at `1mposer.github.io`.
- **GitHub Pages:** the `CNAME` file in this repo holds the name `timeit.ae`. Do not delete it, or the site goes back to the old address. HTTPS is forced, and GitHub renews the certificate.
- **Email:** AEserver includes email forwarding for the domain. No address is set up yet.

To move the site to a different host, change the DNS records first. Then remove the `CNAME` file.
