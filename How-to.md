## 1️⃣ Welcome experience

When the extension is used in a non-SPFx project it will show a 'welcome experience' view. The aim of this view is to provide easy path and guidance for the developer to kick-start a new SPFx project.

![image](https://github.com/pnp/vscode-viva/assets/58668583/a2364f66-9588-4114-ae63-799f0109855f)

Directly from this view, you may create a new project from scratch or from an existing web part, extension or ACE sample, or ACE scenario. 

It is also possible to open an already existing project using `Open folder` button.

Last but not least it is possible to check your local workspace for the needed global dependencies to develop the SPFx project, like the correct Node version, gulp, yeoman etc., and install them if needed with a single click

## 2️⃣ Validate and set up a local workspace

The VS Code extension allows you to validate if your local workspace meets the needed requirements in order to develop an SPFx project. If some requirement is not met then it is possible to install them using the `install` button. The extension checks for the correct Node version and if `gulp-cli`, `yo`, `@microsoft/generator-sharepoint` are installed as well.

![image](https://github.com/pnp/vscode-viva/assets/58668583/3066246c-422f-451c-837b-d75d7fe8ec2b)

Check it out in action 👇

https://github.com/pnp/vscode-viva/assets/58668583/b39397cb-cef6-4dd5-ba01-8cbc192cf580

## 3️⃣ Don't start from scratch - sample galleries

Using the VS Code extension you may browse and pick the sample you are interested in and create a new project based on it. After you select the sample you will be asked to select the location where it will be downloaded and to give a new name for the project. After downloading and renaming VS Code will automatically open this project and run `npm install`.

![create-base-on-spfx-webpart](https://github.com/pnp/vscode-viva/assets/58668583/ab81ff4b-d1ae-40cd-94a0-a59fadddfd69)

It is also possible to use sample galleries outside of the welcome experience view. When within an SPFx project in the Actions section you may find options to open the gallery view of each type.

![image](https://github.com/pnp/vscode-viva/assets/58668583/74e34886-8789-403b-8e77-5ee3cc7cfcbb)

Check it out in action 👇

https://github.com/pnp/vscode-viva/assets/58668583/7cbfe5d9-4d53-4c7f-9a3c-90d4157d279b

## 4️⃣ Scaffold a new SPFx project

Viva Connections Toolkit allows the creation of a new SPFx project using the same scaffolding steps as the official SharePoint Framework Yeoman generator.

![create-a-new-project](https://github.com/pnp/vscode-viva/assets/58668583/ee76230a-0dd1-48af-ad19-1c1e8fef29c6)

## 5️⃣ Login to your tenant & retrieve environment details

The extension also allows you to log in to your Microsoft 365 tenant using [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/). 

![image](https://github.com/pnp/vscode-viva/assets/58668583/4d0f3176-ba88-4a3d-9c8e-6344699780ba)

Thanks to that the extension will retrieve helpful URLs from your tenant like the link to SharePoint main site and tenant level App Catalog as well as site level.

![image](https://github.com/pnp/vscode-viva/assets/58668583/7f8f7c59-2c24-488d-92cc-4b9eaa33f1ae)

Login-in is also required for some actions to work properly like the deploy action which allows to upload of the .sppkg file to the tenant or site-level App Catalog.

Additionally, when an SPFx project is opened the extension will check serve.json file and suggest updating it to set the initialPage property based on the currently logged-in tenant.

## 6️⃣ Gulp tasks

One of the sections of the extension shows all possible Gulp tasks one may run on an SPFx project. The tasks allow you to `clean`, `bundle`, `package`, `serve` the project with a single click.

![image](https://github.com/pnp/vscode-viva/assets/58668583/c0ad04e8-631b-4b08-b9b4-93a34e23d706)

## 7️⃣ Actions

The actions section allows unique functionalities that may significantly boost productivity when working with SPFx projects.

![image](https://github.com/pnp/vscode-viva/assets/58668583/ce996bf8-3b30-4ab8-be79-c5d5d47adc2c)

It is possible to:

### Upgrade project

Uses CLI for Microsoft 365 to create a `.md` report with upgrade guidance to the latest supported SPFx version by the extension. The upgrade guidance provides optional as well as required steps a user needs to take manually in order to upgrade the project. At the end of the guidance file, the user may find a summary of the steps in a single script and a couple of manual steps that need to be taken

![image](https://github.com/pnp/vscode-viva/assets/58668583/b254ff5c-d81f-42b5-82dd-a424938323ca)

Check it out in action 👇

https://github.com/pnp/vscode-viva/assets/58668583/2190fa02-d4df-48a7-b508-ba733fffe48d

For more information check out the [spfx project upgrade command](https://pnp.github.io/cli-microsoft365/cmd/spfx/project/project-upgrade) in the CLI for Microsoft 365 docs.

### Validate current project

Uses CLI for Microsoft 365 to create a `.md` report validation report against the currently used in the project SPFx version.

![image](https://github.com/pnp/vscode-viva/assets/58668583/ed07551b-d38d-4869-9a81-9ea96cf4ed66)

### Rename current project

Uses CLI for Microsoft 365 to rename your project in the following places: package.json, .yo-rc.json, package-solution.json, deploy-azure-storage.json and README.md. When specified it will also generate a new solution ID.

![image](https://github.com/pnp/vscode-viva/assets/58668583/831d3542-628c-4aaf-9df5-270e14da0167)

### Grant API permissions

Uses CLI for Microsoft 365 to grant all API permissions specified in the package-solution.json of the current project.

![image](https://github.com/pnp/vscode-viva/assets/58668583/a3d8ed6a-2926-4d9d-bea7-bd31037b4846)

### Deploy project 

This action will only work when the user is logged in to tenant and the sppkg file is present. The action will deploy the project to the tenant app catalog.

![image](https://github.com/pnp/vscode-viva/assets/58668583/f5785795-0563-4e6e-904c-d26dce4a28a5)

### Add new component

Allows scaffolding a new SPFx project as a new component of the currently opened project.

![image](https://github.com/pnp/vscode-viva/assets/58668583/3ddf48b1-3e72-404f-8313-fb1ff0de1f80)

### CI/CD GitHub Workflow

This action will allow you to generate yaml GitHub workflow that uses CLI for Microsoft 365 GitHub actions to bundle, package, and deploy your project to an app catalog on every code push. It uses CLI for Microsoft 365 under the hood.

![ezgif com-video-to-gif](https://github.com/pnp/vscode-viva/assets/58668583/89f68cc1-8f73-4605-9c1e-86713e57077a)

![image](https://github.com/pnp/vscode-viva/assets/58668583/d42b61f4-6564-44b3-99b3-ea829ba51b17)

### Open sample/scenario galleries of the SPFx web part, extensions or ACEs projects

![image](https://github.com/pnp/vscode-viva/assets/58668583/4b24089a-f65d-46e0-aeba-1c2715b5296e)

## 8️⃣ Help and feedback section

The help and feedback section is a group of links that will redirect the user to documentation, learning paths, ACE designer, MS Graph Explorer, PnP Discord channel, Viva Connections Toolkit repo, and many more.

![image](https://github.com/pnp/vscode-viva/assets/58668583/2e3fabd2-7831-4b12-bc52-136ae557e628)

## 📃 Commands

ID | Title | Keyboard Shortcuts | Menu Contexts
-- | -- | -- | --
viva-connections-toolkit.checkDependencies | Check dependencies |   |  
viva-connections-toolkit.installDependencies | Install dependencies |   |  
viva-connections-toolkit.createProject | Create new project |   |  
viva-connections-toolkit.addToProject | Add component to project |   | commandPalette
viva-connections-toolkit.executeTerminalCommand | Execute terminal command |   | commandPalette
viva-connections-toolkit.upgradeProject | Upgrade project to latest SPFx version |   | commandPalette
viva-connections-toolkit.deployProject | Deploy the project |   | explorer/context
viva-connections-toolkit.showACESampleGallery | Open the Adaptive Card Extensions (ACEs) Samples gallery |   |  
viva-connections-toolkit.showACEScenariosGallery | Open the Adaptive Card Extensions (ACEs) Scenarios gallery |   |  
viva-connections-toolkit.showExtensionsSampleGallery | Open the SharePoint Framework Client-Side Web Part Samples gallery |   |  
viva-connections-toolkit.showWebpartSampleGallery | Open the SharePoint Framework Extensions Samples gallery |   |  
viva-connections-toolkit.validateProject | Validate project |   | commandPalette
viva-connections-toolkit.renameProject | Rename project |   |  
viva-connections-toolkit.grantAPIPermissions | Grant API permissions |   |  
viva-connections-toolkit.pipelineGitHub | Generate GitHub CI/CD workflow |   |  
viva-connections-toolkit.login | Sign in to M365 |   |  
viva-connections-toolkit.logout | Sign out from M365 |   | view/item/context
