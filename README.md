# E2FX-EDGE Website

Public, static information website for E2FX-EDGE Gold Market Intelligence.

- Homepage: https://edge.e2fx.co.za/
- Privacy policy: https://edge.e2fx.co.za/privacy.html
- Terms: https://edge.e2fx.co.za/terms.html

## Hosting

GitHub Pages (source: `main` branch, root `/`). Use custom domain `edge.e2fx.co.za` in Settings > Pages. At the DNS provider, create a `CNAME` record for host `edge` pointing to `e2fx-edge.github.io`. Do not point the subdomain at the production Ubuntu VM. Enable HTTPS after DNS verification and certificate issuance.

## Security

This repository must contain only public website assets. Never commit OAuth client secrets, token files, MT5 credentials, market ingestion endpoints, or production logs.

## Editorial notes

Privacy and terms text is a draft to be reviewed by the operator for accuracy, especially contact method, actual retention/deletion, data disclosures, and applicable legal requirements. The schedule is planned, not a guarantee of ongoing publication. Google may require independent domain and OAuth application verification.
