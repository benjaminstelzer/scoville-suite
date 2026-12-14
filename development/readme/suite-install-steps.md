Give your agent this request.

```text
Install and enable the complete suite for all my projects from the packages/ directory of {{ include: suite.repository }}.
Preserve personal settings and unrelated Skills. Ask before overwriting conflicting customizations.
Report the installed location and whether the host discovers every member.
```

If your host can't install from GitHub, download the repository and copy each
`packages/<name>/<name>/` directory into the host's Skills location. Don't mix
standalone and suite copies of the same Skill.

### Upgrading

Update all the Skills in your edition together. Keep your project settings
and leave unrelated Skills in place.
