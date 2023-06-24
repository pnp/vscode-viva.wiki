## 🙋‍♂️ Contribute guidance 

👉 Before you start working on an issue, be sure to check out our [Contribution guidelines](https://github.com/pnp/vscode-viva/blob/main/contributing.md) file in the repo 👍.

## 📃 Solution details 

🏗️ work in progress 👨‍💻, stay tuned for new content to arrive 👀

## 👷‍♂️ Build and extend 

🏗️ work in progress 👨‍💻, stay tuned for new content to arrive 👀

## 🦾 Pipelines

Currently in the project we have 3 pipelines:

- [Pre-Release](https://github.com/pnp/vscode-viva/blob/main/.github/workflows/release-beta.yml) - This pipeline should be run on `dev` branch. It is only possible to trigger this pipeline manually. The aim is to release a VSCode extension version as a Pre Release so specifying `--pre-release` option. It should be used to deliver the latest features that were developed and will be released with new major version, so that it may be tested in a pre-release (beta) in order to collect feedback. Before this pipeline is started we should check if: 
    - in the package.json file the version was increased in the patch section. So for example x.y.**1**
- [Main Release](https://github.com/pnp/vscode-viva/blob/main/.github/workflows/release.yml) - This pipeline should be run on `main` branch. It is possible to trigger it manually but also it will be started when a new `release` is issued via GitHub (so a new tag is created as well). It should be used to deliver a new major or minor version of the extension. Before this pipeline is started we should check if: 
    - in the package.json file the version was increased in either major or minor parts. So for example **1**.**1**.x
    - the change log file was updated with details for the new release 
    - all the new features are documented in the wiki and added to the readme file
    - a vsce package is created so that it may be included in the release
- [Update samples data](https://github.com/pnp/vscode-viva/blob/main/.github/workflows/update-samples.yml) - It actually does not matter on which branch this pipeline will run as it does not work with the source files of this project. It may be triggered manually or it will trigger as scheduled, once a week on Saturday. The aim of this pipeline is to recheck the PnP SPFx web parts, SPFx extensions, ACE's sample repos and create local `json` files kept in the data folder which will have the info about each sample. The pipeline opens the PR so that the changes may be reviewed and merged manually (they have to be merged to the `main` branch). The Viva Connections Toolkit uses those files in order to create the sample gallery views. That way allows to keep the samples up to date without the need to release a new version of the extension. There are no prerequisites that need to be met in order to run this pipeline.