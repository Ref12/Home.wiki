Our indexing pipeline handles some common cases automatically or with minimal configuration. However, the tips below can help improve chances of successfully indexing a repository.

- Having a top level *.proj or *.sln file which can be built with a simple call to [dotnet build](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-build).
- Having a top level cmd file which builds the repository's code which can produce [binlog files](https://github.com/dotnet/msbuild/blob/main/documentation/wiki/Binary-Log.md) to a configurable folder. Be sure to mention how binlog file path should be specified (i.e. which environment variable or command line argument).

NOTE: Currently, indexing takes place on the 'windows-latest' [hosted runner](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources). If testing build for indexing, testing on the windows-latest runner will reduce chances of discrepancies.
