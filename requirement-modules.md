# Requirement Modules v2

- Requirements imported from external modules must be copied into the `spec/modules/` directory and treated as normative project requirements.
- When an imported module's source declares a version other than version zero, that version must be recorded in the local module file so the exact source specification remains traceable.
- It is not allowed to alter module-files in any way. Updating the requirements-modules according to the references is the only thing an agent is allowed to change in the spec-folder.

## Usage
- The following is an example spec, how requirement-modules should be included into a project-specification.
- All the modules are listed so one can easily delete the ones that are not needed. Don't use these modules. They are just an example.

```
**Important:** before doing anything else, load these requirement-modules and read them. They are equaly important than the rest of this spec:
- github.com/timble-one/coding-rules/requirement-modules.md v2
- github.com/timble-one/coding-rules/autodeployment.md v4
- github.com/timble-one/coding-rules/codestyle.md v1
- github.com/timble-one/coding-rules/docker.md v5
- github.com/timble-one/coding-rules/git.md v0
- github.com/timble-one/coding-rules/look-and-feel.md v2
- github.com/timble-one/coding-rules/security.md v6
- github.com/timble-one/coding-rules/traefik.md v2
- github.com/timble-one/coding-rules/typescript.md v2
- github.com/timble-one/coding-rules/oidc.md v0
- github.com/timble-one/coding-rules/python.md v0
- github.com/timble-one/coding-rules/dev/data-transfer.md v0
- github.com/timble-one/coding-rules/dev/dev-container.md v0
- github.com/timble-one/coding-rules/dev/dev-server.md v3
- github.com/timble-one/coding-rules/dev/submodule-decoupling.md v0
```