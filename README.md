# Downstream Repo Template

Copy these files into a content repository to enable automatic publish to openEQUELLA.

## Files

- `.github/workflows/oeq-publish.yml` — triggers publish on push to `main`
- `metadata.json` — required metadata for the linked openEQUELLA item
- `oeq-mapping.json` — optional XPath overrides for metadata XML generation

## Required GitHub secrets

- `OEQ_BASE_URL`
- `OEQ_OAUTH_CLIENT_ID`
- `OEQ_OAUTH_CLIENT_SECRET`

## Optional GitHub secrets

- `OEQ_X_WAF_BYPASS`

## Required workflow permissions

The workflow in `.github/workflows/oeq-publish.yml` must include:

```yaml
permissions:
	actions: read
	contents: read
```

- `actions: read` allows the run to download and use actions.
- `contents: read` allows `actions/checkout` to fetch repository files.

If the master action repository is private, also enable access in
`byui-library/oe-github` under **Settings > Actions > General > Access**
so your downstream repository is allowed to use this action.

## CI/CD variable configuration

Configure the three values below in your repository or organization CI/CD settings.

| Variable | Required | Example | Purpose |
| --- | --- | --- | --- |
| `OEQ_BASE_URL` | Yes | `https://oeq.your-org.edu` | Base URL for your openEQUELLA environment. |
| `OEQ_OAUTH_CLIENT_ID` | Yes | `github-publisher-client` | OAuth client id used by the publish action. |
| `OEQ_OAUTH_CLIENT_SECRET` | Yes | `[REDACTED]` | OAuth client secret used to request access tokens. |
| `OEQ_X_WAF_BYPASS` | No | `[REDACTED]` | Sent as the `X-WAF-Bypass` header on every REST call so a WAF can allow the action through. |

Recommended setup:

1. Add variables as encrypted secrets (never commit them in repo files).
2. Scope them at organization level if multiple content repos will publish to the same openEQUELLA tenant.
3. Restrict secret access to trusted branches and workflows.

If you mirror this workflow into GitLab CI, create the same key names as CI/CD variables:

- `OEQ_BASE_URL`
- `OEQ_OAUTH_CLIENT_ID`
- `OEQ_OAUTH_CLIENT_SECRET`
- `OEQ_X_WAF_BYPASS` (optional)

## Required workflow input wiring

The workflow passes `${{ github.repository_id }}` into the master action as `repo_project_id`. Do not hard-code this value in repository files.

The action reference in `.github/workflows/oeq-publish.yml` must point to:

```yaml
uses: byui-library/oe-github/master-action@main
```

If your downstream run fails with `Unable to resolve action ... repository not found`, check both items below:

1. The `uses` line exactly matches the value above (including `/master-action`).
2. If `byui-library/oe-github` is private, open that repository settings and allow Actions access from your downstream repository (or from all repositories under the same owner/org).

## Debug Logging

To enable debug logging for troubleshooting, set the `DEBUG` environment variable in your workflow:

```yaml
env:
  OEQ_BASE_URL: ${{ secrets.OEQ_BASE_URL }}
  OEQ_OAUTH_CLIENT_ID: ${{ secrets.OEQ_OAUTH_CLIENT_ID }}
  OEQ_OAUTH_CLIENT_SECRET: ${{ secrets.OEQ_OAUTH_CLIENT_SECRET }}
	DEBUG: true
```

Debug logs will show configuration resolution, mapping selection, file discovery, staging uploads, and create/update decisions.

## WAF Bypass Header

If a Web Application Firewall in front of your openEQUELLA instance occasionally blocks requests
from this action, set the `OEQ_X_WAF_BYPASS` secret to a shared bypass value configured on the WAF.
When set, every REST call (including the OAuth token request) sends it as the `X-WAF-Bypass` header:

```yaml
env:
  OEQ_BASE_URL: ${{ secrets.OEQ_BASE_URL }}
  OEQ_OAUTH_CLIENT_ID: ${{ secrets.OEQ_OAUTH_CLIENT_ID }}
  OEQ_OAUTH_CLIENT_SECRET: ${{ secrets.OEQ_OAUTH_CLIENT_SECRET }}
  OEQ_X_WAF_BYPASS: ${{ secrets.OEQ_X_WAF_BYPASS }}
```

If the secret is not set, no `X-WAF-Bypass` header is sent.

## metadata.json reference

`metadata.json` is required and must exist in the repository root (unless you override `metadata_file` in the workflow).

Example:

```json
{
	"title": "Example Repository Title",
	"description": "Short summary of the repository content.",
	"keywords": ["biology", "assessment", "open-resource"],
	"collectionName": "Open Resources"
}
```

Field guidance:

- `title`: Display title for the openEQUELLA item.
- `description`: Human-readable summary.
- `keywords`: List of tags for discovery.
- `collectionName`: openEQUELLA collection display name used by the action to resolve collection UUID.

## Adoption steps

1. Copy the workflow and JSON files into the target repo.
2. Update `metadata.json` with the correct title, description, keywords, and `collectionName`.
3. If the default XPaths are correct, you may delete `oeq-mapping.json`.
4. Add the three required secrets to the repo or organization.
5. Push to `main` and verify the GitHub Actions run.

## Notes

- `projectId` is reserved by the action and always maps to `/xml/item/projectId`.
- Keyword mappings can point to either a container node like `/xml/item/keywords` or a repeated leaf path like `/xml/item/keywords/item`.
