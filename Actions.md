The actions section allows unique functionalities that may significantly boost productivity when working with SPFx projects.

![image](https://github.com/pnp/vscode-viva/assets/58668583/ce996bf8-3b30-4ab8-be79-c5d5d47adc2c)

It is possible to:

## Upgrade project

Uses CLI for Microsoft 365 to create a `.md` report with upgrade guidance to the latest supported SPFx version by the extension. The upgrade guidance provides optional as well as required steps a user needs to take manually in order to upgrade the project. At the end of the guidance file, the user may find a summary of the steps in a single script and a couple of manual steps that need to be taken

![image](https://github.com/pnp/vscode-viva/assets/58668583/b254ff5c-d81f-42b5-82dd-a424938323ca)

Check it out in action 👇

https://github.com/pnp/vscode-viva/assets/58668583/2190fa02-d4df-48a7-b508-ba733fffe48d

For more information check out the [spfx project upgrade command](https://pnp.github.io/cli-microsoft365/cmd/spfx/project/project-upgrade) in the CLI for Microsoft 365 docs.

## Validate current project

Uses CLI for Microsoft 365 to create a `.md` report validation report against the currently used in the project SPFx version.

![image](https://github.com/pnp/vscode-viva/assets/58668583/ed07551b-d38d-4869-9a81-9ea96cf4ed66)

## Rename current project

Uses CLI for Microsoft 365 to rename your project in the following places: package.json, .yo-rc.json, package-solution.json, deploy-azure-storage.json and README.md. When specified it will also generate a new solution ID.

![image](https://github.com/pnp/vscode-viva/assets/58668583/831d3542-628c-4aaf-9df5-270e14da0167)

## Grant API permissions

Uses CLI for Microsoft 365 to grant all API permissions specified in the package-solution.json of the current project.

![image](https://github.com/pnp/vscode-viva/assets/58668583/a3d8ed6a-2926-4d9d-bea7-bd31037b4846)

## Deploy project 

This action will only work when the user is logged in to tenant and the sppkg file is present. The action will deploy the project to the tenant app catalog.

![image](https://github.com/pnp/vscode-viva/assets/58668583/f5785795-0563-4e6e-904c-d26dce4a28a5)

## Add new component

Allows scaffolding a new SPFx project as a new component of the currently opened project.

![image](https://github.com/pnp/vscode-viva/assets/58668583/3ddf48b1-3e72-404f-8313-fb1ff0de1f80)

## CI/CD GitHub Workflow

This action will allow you to generate yaml GitHub workflow that uses CLI for Microsoft 365 GitHub actions to bundle, package, and deploy your project to an app catalog on every code push. It uses CLI for Microsoft 365 under the hood.

![ezgif com-video-to-gif](https://github.com/pnp/vscode-viva/assets/58668583/89f68cc1-8f73-4605-9c1e-86713e57077a)

![image](https://github.com/pnp/vscode-viva/assets/58668583/d42b61f4-6564-44b3-99b3-ea829ba51b17)

## Open sample/scenario galleries of the SPFx web part, extensions or ACEs projects

![image](https://github.com/pnp/vscode-viva/assets/58668583/4b24089a-f65d-46e0-aeba-1c2715b5296e)