## 🙋‍♂️ Contribute guidance 

👉 Before you start working on an issue, be sure to check out our [Contribution guidelines](https://github.com/pnp/vscode-viva/blob/main/contributing.md) file in the repo 👍.

## 📃 Solution details 

The project is a VS Code extension that uses many topical VS Code extension components like panels, providers, commands, webviews etc. 

### 👉 Project structure

The main definition of the project is (as always) in the `package.json` file. Besides the dependencies in that file we may find most of the VS Code extension capabilities (some almost fully defined like welcome experience or commands) and details present in the VS Code marketplace.

```
├── assets // Keeps all the graphical files connected to the project (either used in the extension or in docs)
│   └── images // Keeps images used in readme file
├── data // Keeps .json files which store info about all the samples or scenarios of a given PnP sample gallery repo
├── scripts // Keeps all the scripts used for maintenance or in pipelines
├── src 
│   ├── constants 
│   ├── models
│   ├── panels // Panels are the sections you see in the action pane. Here we decide if we show welcome experience or the SPFx project panels and what is their behavior
│   ├── providers
│   ├── services // Groups functionalities dedicated to a specific feature or service (like Scaffolder)
│   ├── utils // Groups all small helper methods
│   ├── webivew // Groups all webviews used in this extension 
│   └── extension.ts // Main point of the extension that runs on start and registers all other components
├── syntaxes
├──  webpack
├── .eslintrc.json
├── .vscodeignore
├── postcss.config.js
├── tailwind.config.js
└──  tsconfig.json
```

### 👉 Tech used

The extension was developed using the following tech:

- CLI for Microsoft 365
- React.js
- TypeScript
- tailwindcss
- webpack

### 👉 Extension Capabilities

The extension uses the following VS Code extension capabilities:

- [commands](https://code.visualstudio.com/api/ux-guidelines/command-palette)
- [notifications](https://code.visualstudio.com/api/ux-guidelines/notifications)
- [webviews](https://code.visualstudio.com/api/ux-guidelines/webviews)
- [extending activity bar](https://code.visualstudio.com/api/ux-guidelines/activity-bar)
- [panel](https://code.visualstudio.com/api/ux-guidelines/panel)/[views](https://code.visualstudio.com/api/ux-guidelines/views) in activity bar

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