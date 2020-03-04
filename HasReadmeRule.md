## `HasReadmeRule`

This rule checks that repository has a README.md defined. A readme file may of the form `readme` or `readme.***` where the '***' extension may be between 1 and 3 characters long. The readme file name is also case invariant.

Readme file is used to improve the maintainability of our repositories. Readme should at least
describe what project does and how project can be built/developed

See https://help.github.com/en/github/creating-cloning-and-archiving-repositories/about-readmes for
more information about GitHub readmes

Automatic fix for this rule creates a pull request with a README.md template.
Template is based on https://raw.githubusercontent.com/protacon/repository-validator/master/README_TEMPLATE.md


To ignore HasReadmeRule validation, use following `repository-validator.json`

```json
{
    "Version":"1",
    "IgnoredRules": [
        "HasReadmeRule"
    ]
}
```

