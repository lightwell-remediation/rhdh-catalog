# Developer Hub catalog

Catalog for Red Hat Developer Hub 2.1. The root Location imports the software templates
and the default organization entities.

## Register the catalog

The Developer Hub instance needs:

- a GitHub integration for `github.com` whose token can create and push repositories in the target organization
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

| Parameter | Default | Used for |
| --- | --- | --- |
| Name |  | Project name, repository name, and every `lw-apache-cxf-sample` reference in the generated source |
| GitHub organization | `lightwell-remediation` | GitHub organization that receives the repository |

#### Workflow

1. **Declare catalog-info.yaml** renders `templates/apache-cxf-template/catalog/catalog-info.yaml` for the new component, with TechDocs and the GitHub project slug.
2. **Fetch skeleton** renders `templates/apache-cxf-template/skeleton/` into the repository contents. GitHub Actions workflow files are copied without templating.
3. **Publish to GitHub** creates a public repository at `github.com/<organization>/<name>` on branch `main`.
4. **Register in the catalog** imports `/catalog-info.yaml` from that repository into Developer Hub.

#### Generated repository

The new repository keeps the sample source layout: Maven project, `settings.xml`, application and test sources, logos, and these workflows:

- `.github/workflows/sbom.yml`
- `.github/workflows/upload-sbom.yml`

`sbom.yml` still generates `sbom.json` on the first push that changes `pom.xml`. The generated
component includes a TechDocs site (`mkdocs.yml` and `docs/`) so Developer Hub can publish
documentation for every new project.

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
organization/catalog-info.yaml
  Location for the default organization entities
organization/domains.yaml
organization/systems.yaml
organization/groups.yaml
organization/users.yaml
```
