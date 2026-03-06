# Facelessly

Facelessly is an AI video creation platform built around a gateway-first microservice architecture.

## Platform URLs

- Website: https://facelessly.cloud
- Public API: https://api.facelessly.cloud

## Repositories

- `api-gateway`: Public API entrypoint, auth enforcement, routing, and rate limiting
- `auth-service`: Authentication, sessions, roles, permissions, and invitations
- `credit-service`: Credit balances, ledger history, and internal credit mutations
- `video-service`: AI video pipeline orchestration, workers, storage, and subtitles
- `publish-service`: Social OAuth, copy generation, and publishing workflows
- `billing-service`: Stripe billing, plans, subscriptions, and top-up flows
- `admin-service`: Internal analytics, reporting, and platform operations
- `web-app`: Landing site, main application, and admin web frontend
- `mobile-app`: React Native client

## Public API Routing

All public service access should flow through the API gateway:

- `https://api.facelessly.cloud/auth`
- `https://api.facelessly.cloud/credits`
- `https://api.facelessly.cloud/videos`
- `https://api.facelessly.cloud/publish`
- `https://api.facelessly.cloud/billing`
- `https://api.facelessly.cloud/admin`

## Architecture

- Next.js frontend for web experiences
- React Native mobile app
- NestJS microservices
- MySQL for service-owned data
- Redis and Bull for async pipeline work
- Cloudflare R2 for generated asset storage

## Notes

- Backend services are service-owned and should not be exposed directly as separate public domains.
- The gateway is the canonical public API surface.
