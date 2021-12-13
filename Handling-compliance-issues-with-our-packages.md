Our packages are monitored for compliance. If there are any dependencies on packages with security/compliance vulnerabilities, they get reported. You could find such vulnerabilities [here](https://dev.azure.com/azure-sdk/internal/_componentGovernance/101977?_a=alerts&typeId=7613604&alerts-view-option=active) 

If there are any security vulnerabilities, it is our responsibility to resolve it. If you analyze the security vulnerability, it would usually tell us what the dependencies are that are having any security issues. Once you found the package and the version that causes the issue, the resolution is simple and straightforward. (Actually, you could find that in the recommendation section)

For example, take a look at this [reported vulnerability](https://dev.azure.com/azure-sdk/internal/_componentGovernance/101977/alert/5809940?typeId=7613604). This reports a vulnerability with `ansi-regex` package. As you could see in the recommendation section, the solution is to upgrade the version of the package from `4.1.0` to `5.0.1`. 

To resolve the issue, upgrade the version and create a PR. 

1. Sometimes, the dependencies are direct dependencies. i.e. Our packages depend on them directly. So, it is much easier to update them.
2. Sometime, we have dependencies that depend on packages with vulnerabilities. So, the solution would be to update our dependency to the correct version which will solve the issue. For example, You could find a sample PR [here](https://github.com/Azure/azure-sdk-for-js/pull/19248). In this PR, the version of package `nyc` is updated from version `14.0.0` to `15.0.0`. This would help us resolve the issue with `ansi-regex`. 



