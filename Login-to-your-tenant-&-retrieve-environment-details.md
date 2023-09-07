The extension also allows you to log in to your Microsoft 365 tenant using [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/). 

![image](https://github.com/pnp/vscode-viva/assets/58668583/4d0f3176-ba88-4a3d-9c8e-6344699780ba)

Thanks to that the extension will retrieve helpful URLs from your tenant like the link to SharePoint main site and tenant level App Catalog as well as site level.

![image](https://github.com/pnp/vscode-viva/assets/58668583/7f8f7c59-2c24-488d-92cc-4b9eaa33f1ae)

Login-in is also required for some actions to work properly like the deploy action which allows to upload of the .sppkg file to the tenant or site-level App Catalog.

Additionally, when an SPFx project is opened the extension will check serve.json file and suggest updating it to set the initialPage property based on the currently logged-in tenant.