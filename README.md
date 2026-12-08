# SEPA Payment File Builder

BETA. IBAN check and pain.001.001.03 credit transfer XML generation. **The XML is not validated against the XSD and not tested with any bank.** Validate with your bank before real use.

## Endpoints
- `POST /v1/iban/validate`: validate an IBAN (mod-97)
- `POST /v1/pain001/generate`: generate pain.001.001.03 XML from JSON
- `POST /v1/pain001/inspect`: read back a pain.001 XML

Hosted version on RapidAPI (free plan): https://rapidapi.com/salatrirtech/api/sepa-payment-file-builder . The free host may sleep (about 1 min cold start).

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production. MIT license.
