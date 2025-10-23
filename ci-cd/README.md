# Repository and Branch Overview

The project is organized into four repositories, each with its own purpose and branch structure.
All repositories follow a consistent branching model to simplify automation and CI/CD orchestration through Jenkins.

---

## 1. Infrastructure Repository (`infra-repo`)

**Purpose:**
Contains the Infrastructure as Code configuration (Terraform, Ansible, Jenkins setup, and Configuration as Code).

**Branches:**

* `main`: stable production infrastructure.
* `develop`: staging environment configuration.
* `feature/*`: new infrastructure modules or configuration changes.
* `release/*`: infrastructure version candidates.
* `hotfix/*`: urgent fixes for production environments.

**Protection:**

* `main` and `develop` are protected.
* Only Pull Requests with Jenkins validation can be merged.
* Direct commits to protected branches are not allowed.

---

## 2. Services Repository (`services-repo`)

**Purpose:**
Hosts all microservices, their Dockerfiles, tests, and CI/CD pipelines.

**Branches:**

* `main`: production-ready code and images.
* `develop`: integration branch for staging deployments.
* `feature/*`: new features, bug fixes, or refactors.
* `release/*`: versions prepared for release.
* `hotfix/*`: emergency fixes for production.

**Protection:**

* `main` and `develop` are protected.
* Merges require Pull Requests and successful build/test validation.
* Jenkins automatically triggers builds and deployments per branch.

---

## 3. Operations Repository (`ops-repo`)

**Purpose:**
Contains Kubernetes manifests, Helm charts, monitoring, and deployment automation.

**Branches:**

* `main`: manifests for production deployment.
* `develop`: manifests for staging.
* `feature/*`: experimental or new operational configurations.
* `release/*`: stable deployment configurations for promotion.
* `hotfix/*`: urgent corrections in production configuration.

**Protection:**

* `main` and `develop` are protected.
* Only approved Pull Requests with successful deployment validation can be merged.
* Changes in `main` automatically trigger production redeployment.

---

## 4. Documentation Repository (`docs-repo`)

**Purpose:**
Centralized technical documentation, project reports, and deliverables.
Also used to publish documentation via MkDocs.

**Branches:**

* `main`: published documentation (final versions).
* `develop`: editable and review stage for new content.
* `docs/*`: new or updated documentation sections.
* `release/*`: documentation versions aligned with software releases.

**Protection:**

* `main` is protected.
* Updates go through Pull Requests and review.
* Jenkins or MkDocs automatically publishes changes from `main`.