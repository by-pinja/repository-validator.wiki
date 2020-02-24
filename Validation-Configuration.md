# Repository Validation Configuration guide

Each individual repository may contain a `repository-validator.json` file which can be used
to configure the way that the repository is validated. Currently, it can be used to
ignore certain rules by adding the class name to an `IgnoredRules` array.

Example `repository-validator.json` file which ignores 4 rules.
```
{
    "Version": "1",
    "IgnoredRules": [
        "HasDescriptionRule",
        "HasNewestPtcsJenkinsLibRule",
        "HasReadmeRule"
        "HasLicenseRule"
    ]
}
```

[Rules](Rules) contains specific details for each available rule.