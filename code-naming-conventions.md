# Code Naming conventions
A file naming convention is a systematic method to naming files, folders, packages, repositories and artifacts generated to help us:
- To keep file names, folders, packages and artifacts short but meaningful
- To be consistent
- To ensure the purpose of the file, folder or artifact is quickly and easily identifiable

## Adopted code conventions

[![java](https://img.shields.io/badge/java-java_naming_conventions-007396?logo=Java&style=for-the-badge&logoColor=007396&labelColor=d1d5da)](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html)

[![Maven](https://img.shields.io/badge/Maven-java_naming_conventions-C71A36?logo=apache&style=for-the-badge&logoColor=C71A36&labelColor=d1d5da)](https://maven.apache.org/guides/mini/guide-naming-conventions.html)

### Specific Code naming Conventions
- Use _capital letters rule_ to delimit words, not spaces or underscores.
    - Underscores and spaces may make it harder to find a file and increase the length of name.

### Package naming:
- All packages must be start with the naming _`com.forgerock.securebanking.`_

### Maven
- **name**: must be contain a descriptive name.
- **groupId**: should follow the pattern _`com.forgerock.securebanking`.{group}_
- **artifactId**: the name of the artifact without version following the pattern:
    - _`securebanking-`{artifact-name}_ for generics.
    - _`securebanking-`{platform-name_ _(openbanking, fdx, cdr, etc..)_}-{artifact-name} for specific platform.

### Github repositories names
- The repositories should be start with the prefix `securebanking-` following the same convention defined in [Maven](#Maven) section

```xml
<name>ForgeRock Secure Banking Accelerator Toolkit Implementation</name>
<groupId>com.forgerock.securebanking</groupId>
<artifactId>securebanking-implementation</artifactId>
```

### Usage Exceptions
- It's permited skip the _capital letter rule_ when for some reason is mandatory use other _naming convention_, such as github templates folder or other cases.

# Layout of Repositories
We will manage the different `Secure Banking` specs such as domains, it means that we will have a few domains and each domain will represent different parts of the `Secure Banking Accelerator`, like as example we can have:
- _Domain_ `Secure banking Accelerator` for those generic components that will be common through the `accelerator toolkit` and for the `Secure Banking platform`.
- _Domain_ `OpenBanking` for those specific components of `OpenBanking specs` like as datamodel, errors, apis, etc.
- _Domain_ `FDX` for those specific components of `FDX specs` like as datamodel, errors, apis, etc.
- _Domain_ `XYZ` ....

We will adopt the principle where interfaces and all datatypes passed across an interface are packaged seperately from implementations.

In terms of implementation source each _domain_ will have a set of repositories separated by component type, or application and at the same time these repositories will have different modules to build the artifacts.

Let's see a domain example:

**openbanking domain**
> The repository and package names can be changed, this is only a example to represent a domain concept on `Secure Banking Accelerator` context.
```
[securebanking-openbanking-uk-rs]      <- git repository has same name as top level package
  +-+ securebanking-ob-uk-rs-api       <- Maven module containing spring boot interface and all datatypes required to call the interface
  | + com.forgerock.securebanking.openbanking.uk.rs.api.interface
  | + com.forgerock.securebanking.openbanking.uk.rs.api.dto
  |
  +-+ securebanking-ob-uk-rs-simulator
  | + com.forgerock.securebanking.openbanking.uk.rs.simulator.application <- spring boot application
  | + com.forgerock.securebanking.openbanking.uk.rs.simulator.controllers <- Implementation of *.rs.api.interfaces
  | + ...
  |
```
```
[securebanking-openbanking-uk-rcs]      <- git repository has same name as top level package
  +-+ securebanking-ob-uk-rcs-api       <- Maven module containing spring boot interface and all datatypes required to call the interface
  | + com.forgerock.securebanking.openbanking.uk.rcs.api.interface
  | + com.forgerock.securebanking.openbanking.uk.rcs.api.dto
  |
  +-+ securebanking-ob-uk-rcs
  | + com.forgerock.securebanking.openbanking.uk.rcs.application <- spring boot application
  | + com.forgerock.securebanking.openbanking.uk.rcs.controllers <- Implementation of *.rcs.api.interfaces
  | + ...
  |
```
```
[securebanking-openbanking-uk-common]    <- git repository has same name as top level package
  +-+ securebanking-ob-uk-common         <- Maven module containing spring boot interface and all datatypes required to call the interface
  | + com.forgerock.securebanking.openbanking.uk.common.interface.errors
  | + com.forgerock.securebanking.openbanking.uk.common.interface.validations
  |
  +-+ securebanking-ob-uk-common-errors
  | + com.forgerock.securebanking.openbanking.uk.common.errors <- Implementation of *.common.interface.errors
  |
  +-+ securebanking-ob-uk-common-validations
  | + com.forgerock.securebanking.openbanking.uk.common.validations <- Implementation of *.common.interface.validations
  | + ...
  |
```