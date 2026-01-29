# API Key Management (Auth Tokens)

Perplexity supports generating and revoking short-lived auth tokens tied to API groups. Use this when you need delegated access without distributing your long-lived API keys.

## Endpoints

- `POST https://api.perplexity.ai/v2/generate_auth_token`
- `POST https://api.perplexity.ai/v2/revoke_auth_token`

## Notes

- Create **API groups** in the Perplexity console first.
- Treat group keys like secrets; issue short-lived tokens to clients instead of exposing group keys.
- Keep token issuance and revocation in your server/edge layer, not in the browser.

