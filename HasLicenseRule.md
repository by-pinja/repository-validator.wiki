## `HasLicenseRule`

This rule checks that a public repository has a license.

License describes how other people and organizations can use our open
source projects.

See https://help.github.com/en/articles/licensing-a-repository for guidance.

License existence is only checked for public repositories.


To ignore HasLicenseRule validation, use following `repository-validator.json`

```json
{
    "Version":"1",
    "IgnoredRules": [
        "HasLicenseRule"
    ]
}
```

