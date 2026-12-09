# RetrySafe: Idempotent Payment Gateway

A backend payment API prototype that stays safe under retries. Ten simultaneous requests with the same `Idempotency-Key` produce exactly one simulated charge.

**Stack:** Node.js, TypeScript, Express, Prisma, PostgreSQL

**Full documentation, setup steps and API contract:** see [retrysafe/README.md](./retrysafe/README.md)
