# Roadmap

This roadmap is directional, not a promise of delivery dates. Features are not complete until implemented, tested, documented, and released.

## Phase 0 — Repository foundation

- [x] Publish project overview and license
- [x] Add contribution and security policies
- [x] Define architecture boundaries
- [ ] Confirm maintainer contact and governance
- [ ] Add CI checks and branch protection

## Phase 1 — Application foundation

- [ ] Composer autoloading and application bootstrap
- [ ] Configuration loader with environment validation
- [ ] Structured logging
- [ ] Database connection factory and migration runner
- [ ] Health endpoint
- [ ] PHPUnit baseline and static analysis

## Phase 2 — Identity and access

- [ ] Authentication and session lifecycle
- [ ] RBAC permission model
- [ ] MFA support
- [ ] Rate limiting and login protection
- [ ] Append-only audit event model

## Phase 3 — Server adapters

- [ ] WebServerAdapter contract
- [ ] Nginx adapter: inspect/config-test/reload operations
- [ ] OpenLiteSpeed adapter: inspect/config-test/reload operations
- [ ] Safe privileged-operation boundary
- [ ] Integration tests in disposable environments

## Phase 4 — Hosting features

- [ ] Domain and virtual-host management
- [ ] Website and system-user lifecycle
- [ ] TLS certificate lifecycle
- [ ] Database and database-user management
- [ ] Backup and restore
- [ ] Monitoring and resource reporting

## Phase 5 — Ecosystem

- [ ] Public REST API documentation
- [ ] Module SDK and compatibility policy
- [ ] Translation workflow (tr-TR, en-US)
- [ ] Plugin signing and trust model
- [ ] First stable release
