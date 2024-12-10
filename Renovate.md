A better dependabot.

Auto-update dependencies.

[Docs](https://docs.renovatebot.com/)

# Useful options
`configMigration: true` [Auto-migrate config changes](https://docs.renovatebot.com/configuration-options/#configmigration)

# group multiple dependencies
This [groups dependencies](https://docs.renovatebot.com/configuration-options/#groupname) together into a single PR.
```json
{
  "packageRules": [
    {
      "matchPaths": ["apps/istio/**"],
      "groupName": "istio"
    }
  ]
}
```

# Renovate and private packages
I did a little write-up in the pyoci repo: https://github.com/AllexVeldman/pyoci#renovate--ghcrio
