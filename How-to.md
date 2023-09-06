## 1️⃣ Welcome experience

When the extension is used in a non-SPFx project it will show a 'welcome experience' view.

![image](https://github.com/pnp/vscode-viva/assets/58668583/a2364f66-9588-4114-ae63-799f0109855f)

Directly from this view, you may create a new project from scratch or from an existing web part, extension or ACE sample, or ACE scenario. 

It is also possible to open an already existing project using `Open folder` button.

Last but not least it is possible to check your local workspace for the needed global dependencies to develop SPFx solution, like the correct Node version, gulp, yeoman etc. and install them if needed.

## 2️⃣ Validate and set up a local workspace

The VS Code extension allows you to validate if your local workspace meets the needed requirements in order to develop SPFx solution. If some requirement is not met then it is possible to install them using the `install` button. The extension check for the correct Node version and if `gulp-cli`, `yo`, `@microsoft/generator-sharepoint` are installed as well.

![image](https://github.com/pnp/vscode-viva/assets/58668583/3066246c-422f-451c-837b-d75d7fe8ec2b)

## 3️⃣ Don't start from scratch - sample galleries

Using the VS Code extension you may browse and pick the sample you are interested in and create a new project based on it. After you select the sample you will be asked to select the location where it will be downloaded and to give a new name for the project. After downloading and renaming VS Code will automatically open this project and run `npm install`.

![create-base-on-spfx-webpart](https://github.com/pnp/vscode-viva/assets/58668583/ab81ff4b-d1ae-40cd-94a0-a59fadddfd69)

## 4️⃣ Scaffold a new SPFx solution

Viva Connections Toolkit allows the creation of a new SPFx project using the same scaffolding steps as the Yeoman generator. 

![create-a-new-project](https://github.com/pnp/vscode-viva/assets/58668583/ee76230a-0dd1-48af-ad19-1c1e8fef29c6)

## 5️⃣ Login to your tenant and retrieve environment details

The extension also allows you to log in to your Microsoft 365 tenant using [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/). 

![image](https://github.com/pnp/vscode-viva/assets/58668583/8f955832-2caf-4b51-84e4-254603ee1ad2)

Thanks to that the extension will retrieve helpful URLs from your tenant like the link to SharePoint main site and tenant level App Catalog as well as site level.

![image](https://github.com/pnp/vscode-viva/assets/58668583/7f8f7c59-2c24-488d-92cc-4b9eaa33f1ae)

Login-in is also required for some actions to work properly like the deploy action which allows to upload the .sppkg file to the tenant or site level App Catalog.

Additionally, when an SPFx project is opened the extension will check serve.json file and suggest updating it to set the initialPage property based on the currently logged-in tenant.

## 6️⃣ Gulp tasks

One of the sections of the extension shows all possible Gulp tasks one may run on a SPFx solution. The tasks allow you to `clean`, `bundle`, `package`, `serve` the solution with a single click.

![image](https://github.com/pnp/vscode-viva/assets/58668583/c0ad04e8-631b-4b08-b9b4-93a34e23d706)

## 7️⃣ Actions

The actions section allows unique functionalities that may significantly boost productivity when working with SPFx solution. It is possible to:
- Upgrade solution - uses CLI for Microsoft 365 to create a `.md` report with upgrade guidance to the latest supported SPFx version by the extension
- Validate current project - uses CLI for Microsoft 365 to create a `.md` report validation report against the currently used in the project SPFx version
- Deploy solution - this action will only work when the user is logged in to tenant and the sppkg file is present. The action will deploy the solution to the tenant app catalog.
- Add new component - allows to scaffold a new SPFx project as new component of the currently opened solution
- +Open sample/scenario galleries of the SPFx web part, extensions or ACEs projects

![image](https://github.com/pnp/vscode-viva/assets/58668583/3cb050e2-1939-43c5-9675-772fc74a6882)

## 8️⃣ Help and feedback section

The help and feedback section is a group of links that will redirect the user to documentation, learning paths, ACE designer, MS Graph Explorer, PnP Discord channel, Viva Connections Toolkit repo, and many more.

![image](https://github.com/pnp/vscode-viva/assets/58668583/08372d24-cb4a-4eb2-b709-6f920e72994d)

## 📃 Commands

ID | Title | Keyboard Shortcuts | Menu Contexts
-- | -- | -- | --
viva-connections-toolkit.checkDependencies | Check dependencies |   |  
viva-connections-toolkit.installDependencies | Install dependencies |   |  
viva-connections-toolkit.createProject | Create new project |   |  
viva-connections-toolkit.addToProject | Add component to project |   | commandPalette
viva-connections-toolkit.executeTerminalCommand | Execute terminal command |   | commandPalette
viva-connections-toolkit.upgradeSolution | Upgrade solution to latest SPFx version |   | commandPalette
viva-connections-toolkit.deploySolution | Viva Connections Toolkit: Deploy the solution |   | explorer/context
viva-connections-toolkit.showACESampleGallery | Viva Connections Toolkit: Open the Adaptive Card Extensions (ACEs) Samples gallery |   |  
viva-connections-toolkit.showACEScenariosGallery | Viva Connections Toolkit: Open the Adaptive Card Extensions (ACEs) Scenarios gallery |   |  
viva-connections-toolkit.showExtensionsSampleGallery | Viva Connections Toolkit: Open the SharePoint Framework Client-Side Web Part Samples gallery |   |  
viva-connections-toolkit.showWebpartSampleGallery | Viva Connections Toolkit: Open the SharePoint Framework Extensions Samples gallery |   |  
viva-connections-toolkit.validateSolution | Validate current solution |   | commandPalette
viva-connections-toolkit.login | Sign in to M365 |   |  
viva-connections-toolkit.logout | Sign out from M365 |   | view/item/context

