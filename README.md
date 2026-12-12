# Senvor with Nuxt

Export SENVOR_API_KEY in the server environment. Use a fresh test key (sv_test_…) from your project. Never commit a real key.

Copy server/api/welcome.post.ts into your existing Nuxt project. Use a local development environment.

Put the file in the server directory of a Nuxt app. POST to /api/welcome to run it.

Check Deliveries for the test message. No email should arrive in the recipient inbox. For HTTP samples, reuse an idempotency key only for identical retries.

Before production, authenticate callers, validate input, choose a verified sender, and derive the recipient from trusted account data.

https://www.usesenvor.com/docs/send-with-nuxt/
