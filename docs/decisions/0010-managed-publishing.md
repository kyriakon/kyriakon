# 0010 Managed publishing uses protected generations and a privilege-separated coordinator

Status: accepted (planning; implementation acceptance outstanding)
Date: 2026-12-07

## Context

Direct public SFTP writes and ordinary Git checkout cannot give a consistent multi-file publication or truthful push acknowledgement across failures. The OpenBSD experiments established viable primitives, not an integrated security proof. A database-backed CMS would sacrifice ordinary portable files and add dependencies.

## Decision

Managed hosting has one private full-file working tree, quota-bound Git history and protected generations. A small supervised Rust coordinator independently authorizes, admits and supervises confined workers, with durable reservations and the existing drain as lifecycle authority. The active generation record is the public-serving authority and durable activation is the logical commit point. Acknowledge publication only after durable reconciliation; fail closed on uncertainty. Preserve independent direct hosting, shell-less accounts and the read-only responder. No privileged content parsing or additional infrastructure dependencies without demonstrated need.

Ordinary pushes are fast-forward only; restore creates a new commit. Explicit member-authorized history purge is the exception: a separately scoped permission, fresh confirmation and one-off authorization permit history replacement, including a UI Purge history action retaining current accepted content. Purge obsolete controlled history and report completion separately from activation. Do not promise erasure from external copies or retained backups; prevent resurrection on restore.

## Consequences

Every writer shares admission and lifecycle fencing; readers pin a generation per request. Native Git/OpenSSH and OpenBSD primitives remain the foundation. Strict quotas, safe recovery, privacy, authorization and integrated Rust-only OpenBSD acceptance remain release gates, including purge cleanup and backup retention. No deployment or implementation approved by this ADR.

## References

- [Publication contract](https://github.com/kyriakon/kyriakon-infra/issues/1236)
- [OpenBSD research](https://github.com/kyriakon/kyriakon-infra/issues/1243) and [evidence PR](https://github.com/kyriakon/kyriakon-infra/pull/1250)
