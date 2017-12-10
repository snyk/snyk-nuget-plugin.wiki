see api [here](https://docs.microsoft.com/en-us/nuget/api/search-query-service-resource)

Start by taking a package, for example: `NUnit.Runners`. (knowing the version we want, we can skip this step)
Insert it into this url:
```
https://api-v2v3search-0.nuget.org/query?q=NUnit.Runners&prerelease=false
```
Find the versions here: data.versions` (array). Find where `"version": "3.7.0",` and the the url in `@id`.
https://api.nuget.org/v3/registration3/nunit.runners/3.7.0.json
take the value of `catalogEntry` and open it
https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json
take `dependencyGroups.dependencies`
Now you have a list of real dependencies and their real versions
e.g
```
"dependencyGroups": [
    {
      "@id": "https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json#dependencygroup",
      "@type": "PackageDependencyGroup",
      "dependencies": [
        {
          "@id": "https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json#dependencygroup/nunit.consolerunner",
          "@type": "PackageDependency",
          "id": "NUnit.ConsoleRunner",
          "range": "[3.7.0, )"
        },
        {
          "@id": "https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json#dependencygroup/nunit.extension.nunitprojectloader",
          "@type": "PackageDependency",
          "id": "NUnit.Extension.NUnitProjectLoader",
          "range": "[3.5.0, )"
        },
        {
          "@id": "https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json#dependencygroup/nunit.extension.vsprojectloader",
          "@type": "PackageDependency",
          "id": "NUnit.Extension.VSProjectLoader",
          "range": "[3.5.0, )"
        },
        {
          "@id": "https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json#dependencygroup/nunit.extension.nunitv2resultwriter",
          "@type": "PackageDependency",
          "id": "NUnit.Extension.NUnitV2ResultWriter",
          "range": "[3.5.0, )"
        },
        {
          "@id": "https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json#dependencygroup/nunit.extension.nunitv2driver",
          "@type": "PackageDependency",
          "id": "NUnit.Extension.NUnitV2Driver",
          "range": "[3.6.0, )"
        },
        {
          "@id": "https://api.nuget.org/v3/catalog0/data/2017.07.14.00.52.03/nunit.runners.3.7.0.json#dependencygroup/nunit.extension.teamcityeventlistener",
          "@type": "PackageDependency",
          "id": "NUnit.Extension.TeamCityEventListener",
          "range": "[1.0.2, )"
        }
      ]
    }
  ],
```