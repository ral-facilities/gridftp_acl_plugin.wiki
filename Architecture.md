# Architecture

## Context


## Containers


## Components


## Technologies

### Tools

- [CMake3](https://cmake.org/) - c++ build file orchestration
- [ninja](https://ninja-build.org/) - c++ build tool

### Languages

- [C++ 11](https://isocpp.org/std/the-standard)

### Frameworks

- [GridFTP](http://toolkit.globus.org/toolkit/docs/latest-stable/gridftp/) - allow 3rd party transfers of large files
- [GoogleTest](https://github.com/google/googletest) - testing and mocking framework for c++

## Quality
### Coding Standards
The GridFTP plugin uses cppcheck for its static code analysis.

It uses lcov and genhtml to check code coverage and generate a html report.

### Security
All code must have the ability to be made open-source, hence no credentials should be stored in the code-base. They can be stored in this project site as only team members have access, similarly any sensitive configuration should also be excluded from the code-base and stored here.

#### Data security
The scientific results are embargoed to the research group involved for the first 3 years. The system must ensure that these security restrictions are maintained. To this end, all of the GridFTP operations should be performed on behalf of the user and consequently preserving their permissions.

### Testing

Due to the nature of the system requiring external components (e.g. GridFTP transfer nodes) some of the integration and system testing will have to be run manually but they will still be based off scripts.

As much effort as possible should be made to automate unit, integration and system testing.