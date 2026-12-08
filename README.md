# SEPA Payment File Builder

BETA. Free host may sleep (about 1 min cold start). IBAN check and pain.001.001.03 credit transfer XML generation. The XML is not XSD-validated and not bank-tested: validate with your bank before use.

## Endpoints
- POST /v1/iban/validate: Validate an IBAN (mod-97)
- POST /v1/pain001/generate: Generate pain.001.001.03 XML
- POST /v1/pain001/inspect: Inspect a pain.001 XML

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production.

MIT license.
