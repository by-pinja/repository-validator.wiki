# Development guide

This document describes basics for `repository-validator` development

## Development flow

1. Create branch from `test`-branch with name `feature/my-feature-name-here` or
`fix/my-fix-name-here`
1. Make your changes to that branch
1. Create pull request to `test`-branch
1. Wait for review
1. Make fixes and/or merge the pull request if it was accepted. If you don't
have permission for that, wait for a person who does.

## Build

This project requires [dotnet core](https://www.microsoft.com/net/download),
see image used in Jenkinsfile for specific requirements.

```powershell
dotnet build
```

## Testing

1. To run the unit tests:
```powershell
dotnet test
```

2. Prepare the azure development environment by creating your own version of `developer-settings.example.json` as `developer-settings.json` and configure the file correctly.
   - Then run `.\Deployment\Prepare-Envrionment.ps1`. For more details, see the script.
      - > You may need to run `pwsh -c Connect-AzAccount` before running the prepare environment script for the first time.
   - Then you can use `.\Testing\Test-Validation.ps1 -ResourceGroup 'resource-group-name'` to test the Azure Function.

E.g.
```bash
pwsh ./Deployment/Prepare-Environment.ps1
pwsh ./Testing/Test-Validation.ps1 -ResourceGroup 'resource-group-name'
```

3. To run the acceptances tests and create `AcceptanceTests/.runsettings`-file with test parameters
using following script
```powershell
./Deployment/Create-RunSettingsFile -ResourceGroup 'resource-group-name'
```

4. You can then use the console interface to run the validation locally. See [Console interface](Console-Runner)

## Code Coverage
There is as `GenerateCodeCoverage.ps1` script in the root of the repository for code coverage report generation.