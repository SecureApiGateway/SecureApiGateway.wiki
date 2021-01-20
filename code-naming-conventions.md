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
We will adopt an OSGi style of layout where interfaces and all datatypes passed across an internface are packaged seperately from implementations. As and example;

```
securebanking-openbanking-uk-rs        <- git repository has same name as top level package
  +-+ securebanking-ob-uk-rs-api        <- Maven module containing spring boot interface and all datatypes required to call the interface
  | + com.forgerock.securebanking.openbanking.uk.rs.api.interface
  | + com.forgerock.securebanking.openbanking.uk.rs.api.dto
  |
  +-+ securebanking-ob-uk-rs-simulator
  | + com.forgerock.securebanking.openbanking.uk.rs.simulator.application
  | + com.forgerock.securebanking.openbanking.uk.rs.simulator.controllers
  | + ...
  |
```  