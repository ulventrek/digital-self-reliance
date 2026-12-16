# Repository consistency checks: portability preview

*A description and fictional example, not a distributed package or a security scanner.*

The proposed utility is a small reporting-only Python command-line checker for a collection of Git repositories. It is derived from an existing operational workflow. It should help project maintainers identify objective inconsistencies without changing a checkout, running services, installing hooks, or making release decisions for them.

## Scope and prerequisites

- Python 3 and Git; exact minimum Python version is not yet validated. The source review and focused synthetic checks used Python 3.12.
- One governance repository and a configured set of other repositories.
- Explicit per-repository origin, role, expected branch, and active backlog.
- No application deployment, API token or internet access required for local validation of fictional checkouts.
- The default documented repository classes and required document paths are intentional conventions of this pattern, not universal requirements for all projects.

## Sample configuration

The names and origins are illustrative and should not be fetched. A compatible sample workspace can be constructed locally with dummy Git repositories.

```json
{
  "repositories": [
    {
      "name": "example-governance",
      "class": "governance",
      "origin": "https://github.com/example-org/example-governance",
      "default_branch": "main",
      "backlog": "docs/migration/remaining-work.md",
      "backlog_status": "Active"
    },
    {
      "name": "example-project",
      "class": "project",
      "origin": "https://github.com/example-org/example-project",
      "default_branch": "main",
      "backlog": "docs/remaining-work.md",
      "backlog_status": "Active"
    }
  ]
}
```

The expected companion authority registry records canonical and historical repositories. It can also describe a preserved older repository superseded by the active project:

```json
{
  "schema_version": 1,
  "owner": "example-org",
  "repositories": [
    {
      "name": "example-governance",
      "authority": "canonical",
      "lifecycle": "active"
    },
    {
      "name": "example-project",
      "authority": "canonical",
      "lifecycle": "active",
      "supersedes": ["old-example"]
    },
    {
      "name": "old-example",
      "authority": "historical",
      "lifecycle": "archived",
      "superseded_by": "example-project"
    }
  ]
}
```

The proposed structure checker reports errors, warnings and informational exceptions. A separate authority checker tests the registry for invalid lifecycle and supersession relationships. A nonzero exit status should mean a configured error was found; warnings require review but do not by themselves fail the check.

## Known limitations of the evaluated baseline

- Remote identity normalization is deliberately GitHub-oriented; other Git hosting systems and URL formats have not been comprehensively tested.
- The checker tests filenames, not file contents or historical commits for secrets, and cannot certify release safety.
- It checks the existence and selected shape of documentation, not the truth of its contents, complete Markdown grammar, or all link anchors.
- Registry relationships are local declarations; actual remote archival state and current checkout behavior must be inspected separately.
- The authority checker detects some invalid supersession links but the evaluated baseline misses a reverse-link case. Full reciprocity is not yet a guaranteed property.
- Malformed configuration and unusual filesystem/Markdown edge cases have not received comprehensive validation.

No installation or release instructions are provided here because the code's provenance, license and public review have not been completed. A private portability experiment demonstrated the narrow configuration-based adaptation on two fictional repositories. The eventual public package should reuse the working code, include a small reproducible fixture, and document the exact coverage and limitations—not introduce a new framework or dependency stack.
