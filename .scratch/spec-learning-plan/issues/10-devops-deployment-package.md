# 10 — DevOps Deployment Package (Multi-Stage Dockerfiles, Helm & ArgoCD)

**What to build:** Production-ready packaging and GitOps deployment configurations, including multi-stage Dockerfiles for all microservices, Helm release charts, and ArgoCD application definitions for automated rolling releases.

**Blocked by:** 01 — Development Infrastructure & Microservice Monorepo Skeleton

**Status:** ready-for-agent

- [ ] Multi-stage Dockerfiles created for `inventory-service`, `subscription-service`, and `ops-dashboard` producing minimal, secure runtime container images.
- [ ] Helm chart templates configured for configurable multi-environment microservice deployments.
- [ ] ArgoCD GitOps pipeline manifests defined for automated rolling release deployments.
- [ ] Docker build validation test confirms container images assemble cleanly without security issues.
