# Pipelines
This project uses github actions to build and release the ghidra plugin. On each commit to the main branch the plugin is build. 
The artifacts can be found in the github actions section. For each release created, a release pipeline creates the artifacts and adds them to the release so they can be downloaded.

# Matrix builds
Each pipeline run can build the plugin for multiple versions of ghidra. To add a new ghidra version the matrix build has to be extended in the ```.github/workflows/build.yml``` and the ```.github/workflows/publish.yml```.
The following information is needed and can be found at the official ghidra release page:

```yaml
matrix:
    version: ["10.1.2"]
    include:
    - version: "10.1.2"
      DOWNLOAD_URL: "https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_10.1.2_build/ghidra_10.1.2_PUBLIC_20220125.zip"
      PACKAGE_NAME: "ghidra_10.1.2_PUBLIC_20220125.zip"
      DIRECTORY_NAME: "ghidra_10.1.2_PUBLIC"
```
