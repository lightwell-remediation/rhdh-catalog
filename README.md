# Developer Hub catalog

Catalog for Red Hat Developer Hub 2.1. The root Location imports the software templates
and the default organization entities.

## Register the catalog

The Developer Hub instance needs:

- a GitHub integration for `github.com` whose token can create and push repositories in the target organization, and can create Actions secrets and variables
- the scaffolder GitHub module that provides `publish:github`
- catalog registration permission when RBAC is enabled: `catalog.entity.create` and `catalog.location.create`

```yaml
integrations:
  github:
    - host: github.com
      token: ${GITHUB_TOKEN}
```

1. Push this repository to GitHub.
2. In Developer Hub, open **Create**, then **Register Existing Component**.
3. Enter the URL of `catalog-info.yaml`, for example `https://github.com/lightwell-remediation/rhdh-catalog/blob/main/catalog-info.yaml`.
4. Select **Analyze**, then **Import**.

`catalog-info.yaml` loads `templates/catalog-info.yaml` and `organization/catalog-info.yaml`.

## Organization

| Kind | Name | Relationship |
| --- | --- | --- |
| Domain | `applications` | Owned by `development` |
| System | `services` | Part of `applications`, owned by `development` |
| Group | `development` | Owns the domain and the system. Member: `guest` |
| User | `guest` | Member of `development` |

## Software templates

Templates live under `templates/`. Add a template by placing it in a new folder and appending
its `template.yaml` to `templates/catalog-info.yaml`.

### Apache CXF Hello World

Onboards the Spring Boot and Apache CXF service from [lw-apache-cxf-sample](https://github.com/lightwell-remediation/lw-apache-cxf-sample). The new component is owned by `development` and belongs to the `services` system.

#### Parameters

The form has four steps.

**Application details**

| Parameter | Default | Used for |
| --- | --- | --- |
| Name |  | Project name, repository name, and every `lw-apache-cxf-sample` reference in the generated source |
| GitHub organization | `lightwell-remediation` | GitHub organization that receives the repository |

**Dependency resolution**

| Parameter | Default | Used for |
| --- | --- | --- |
| Red Hat Dependency Analytics backend | `https://rhda.rhcloud.com` | Backend URL written to `.vscode/settings.json` for application scans |
| Artifact Repository Manager | Nexus | Maven `settings.xml` repository manager integrated with Lightwell Network. Choices: Nexus, JFrog Artifactory |
| Artifact repository base URL | `https://nexus-nexus.apps-crc.testing` | Base URL of Nexus or Artifactory. Maven uses `/repository/maven-public/`. Renovate also checks `/repository/lightwell-remediated/` and `/repository/lightwell-validated/` |

**Red Hat Trusted Profile Analyzer Integration**

| Parameter | Default | Used for |
| --- | --- | --- |
| Trusted Profile Analyzer route |  | Actions variable `TPA_ROUTE` |
| SSO route |  | Actions variable `KEYCLOAK_ROUTE` |
| SSO client id | `cli` | Actions variable `TPA_OIDC_CLIENT_ID` |
| SSO client secret |  | Actions secret `TPA_OIDC_CLIENT_SECRET` |
| SSO realm | `trustify` | Actions variable `TPA_OIDC_REALM` |

**Lightwell remediation trigger** (optional)

| Parameter | Default | Used for |
| --- | --- | --- |
| Remediation trigger URL |  | Payload URL of a repository webhook on `pull_request` events. Empty: no webhook |
| Remediation trigger secret |  | That webhook's secret, checked by the trigger on every delivery |

#### Workflow

1. **Declare catalog-info.yaml** renders `templates/apache-cxf-template/catalog/catalog-info.yaml` for the new component, with TechDocs and the GitHub project slug.
2. **Fetch skeleton** renders `templates/apache-cxf-template/skeleton/` into the repository contents. GitHub Actions workflow files are copied without templating.
3. **Publish to GitHub** creates a public repository at `github.com/<organization>/<name>` on branch `main`. The TPA and SSO routes, client id, and realm are stored as Actions variables. The SSO client secret is stored as the Actions secret `TPA_OIDC_CLIENT_SECRET`.
4. **Connect the remediation trigger** runs only when the trigger URL is set. It adds a repository webhook on `pull_request` events, content type JSON, with the trigger secret, so each Renovate pull request starts a Lightwell remediation that delivers to that same pull request. The Developer Hub GitHub integration token needs **Webhooks: Read and write** on the organization's repositories.
5. **Register in the catalog** imports `/catalog-info.yaml` from that repository into Developer Hub.

#### Generated repository

The new repository keeps the sample source layout: Maven project, `settings.xml`, application and test sources, logos, and these workflows:

- `.github/workflows/sbom.yml`
- `.github/workflows/renovate.yml`

`sbom.yml` generates `sbom.json` on the first push that changes `pom.xml`, then uploads that file to Trusted Profile Analyzer. `renovate.json` points Renovate at the Maven public, remediated, and validated repositories on the artifact repository base URL. `renovate.yml` runs only on demand, from **Actions → Renovate Dependency & Vulnerability Check → Run workflow**. The generated
component includes a TechDocs site (`mkdocs.yml` and `docs/`) so Developer Hub can publish
documentation for every new project.

### Spring Boot LW POC

Onboards the Spring Boot proof of concept from [lw-spring-boot-sample](https://github.com/lightwell-remediation/lw-spring-boot-sample). The new component is owned by `development` and belongs to the `services` system.

#### Parameters

The form has four steps.

**Application details**

| Parameter | Default | Used for |
| --- | --- | --- |
| Name |  | Project name, repository name, and every `spring-boot-lw-poc` reference in the generated source |
| GitHub organization | `lightwell-remediation` | GitHub organization that receives the repository |

**Dependency resolution**

| Parameter | Default | Used for |
| --- | --- | --- |
| Red Hat Dependency Analytics backend | `https://rhda.rhcloud.com` | Backend URL written to `.vscode/settings.json` for application scans |
| Artifact Repository Manager | Nexus | Maven `settings.xml` repository manager integrated with Lightwell Network. Choices: Nexus, JFrog Artifactory |
| Artifact repository base URL | `https://nexus-nexus.apps-crc.testing` | Base URL of Nexus or Artifactory. Maven uses `/repository/maven-public/`. Renovate also checks `/repository/lightwell-remediated/` and `/repository/lightwell-validated/` |

**Red Hat Trusted Profile Analyzer Integration**

| Parameter | Default | Used for |
| --- | --- | --- |
| Trusted Profile Analyzer route |  | Actions variable `TPA_ROUTE` |
| SSO route |  | Actions variable `KEYCLOAK_ROUTE` |
| SSO client id | `cli` | Actions variable `TPA_OIDC_CLIENT_ID` |
| SSO client secret |  | Actions secret `TPA_OIDC_CLIENT_SECRET` |
| SSO realm | `trustify` | Actions variable `TPA_OIDC_REALM` |

**Lightwell remediation trigger** (optional)

| Parameter | Default | Used for |
| --- | --- | --- |
| Remediation trigger URL |  | Payload URL of a repository webhook on `pull_request` events. Empty: no webhook |
| Remediation trigger secret |  | That webhook's secret, checked by the trigger on every delivery |

#### Workflow

1. **Declare catalog-info.yaml** renders `templates/spring-boot-template/catalog/catalog-info.yaml` with the service component and an OpenAPI entity. The component provides `<name>-api`, and the API definition is loaded from `openapi/openapi.yaml`.
2. **Fetch skeleton** renders `templates/spring-boot-template/skeleton/` into the repository contents. GitHub Actions workflow files are copied without templating.
3. **Publish to GitHub** creates a public repository at `github.com/<organization>/<name>` on branch `main`. The TPA and SSO routes, client id, and realm are stored as Actions variables. The SSO client secret is stored as the Actions secret `TPA_OIDC_CLIENT_SECRET`.
4. **Connect the remediation trigger** runs only when the trigger URL is set. It adds a repository webhook on `pull_request` events, content type JSON, with the trigger secret, so each Renovate pull request starts a Lightwell remediation that delivers to that same pull request. The Developer Hub GitHub integration token needs **Webhooks: Read and write** on the organization's repositories.
5. **Register component and API in the catalog** imports `/catalog-info.yaml` from that repository. Developer Hub registers both the service and the API from that file.

#### Generated repository

The new repository keeps the sample source layout: Maven project, `settings.xml`, OpenAPI contract, application and test sources, logos, agent guides, and these workflows:

- `.github/workflows/sbom.yml`
- `.github/workflows/renovate.yml`

`sbom.yml` generates `sbom.json` on the first push that changes `pom.xml`, then uploads that file to Trusted Profile Analyzer. `renovate.json` points Renovate at the Maven public, remediated, and validated repositories on the artifact repository base URL. `renovate.yml` runs only on demand, from **Actions → Renovate Dependency & Vulnerability Check → Run workflow**. The generated
component includes a TechDocs site (`mkdocs.yml` and `docs/index.md`) that links to the
documents already in `docs/`.

## Layout

```text
catalog-info.yaml
  Location for the software templates and the organization
templates/catalog-info.yaml
  Location for each software template
templates/apache-cxf-template/
  template.yaml
  catalog/catalog-info.yaml
  skeleton/
templates/spring-boot-template/
  template.yaml
  catalog/catalog-info.yaml
  skeleton/
organization/catalog-info.yaml
  Location for the default organization entities
organization/domains.yaml
organization/systems.yaml
organization/groups.yaml
organization/users.yaml
```
