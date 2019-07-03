### **Test Checklist to be completed before releasing**

Beforehand:
- Tear down local_fabric
- Of the commands listed below, run some using the Command Palette (Cmd + Shift + P) and others using the UI

Sample and Home Page operations
- Select a Sample from the Home page
- Clone the Sample repository
- Open a contract or application and 'Add to Workspace'
- Close the home page and open it via the top right hand side Blockchain icon (The icon only appears if you have something open in VS Code (including the VS Code welcome page). The home page can also be opened using the Command Palette).

Local_fabric operations
- Create a Smart Contract Project
- Package Smart Contract
- Start the Local Fabric. Confirm the ports listed under 'fabric_runtime' in the User Settings correctly match the associated docker images
- Install Smart Contract
- Instantiate Smart Contract
- Connect to local_fabric in the 'Fabric Gateways' panel and Evaluate a transaction
- Generate Smart Contract Tests & Run them **must do for JavaScript**
- Update the version of the smart contract and Upgrade Smart Contract (Using the contract currently open by selecting the option labelled with 'Open Project').
- Export Connection Profile
- Toggle the local_fabric peer to use Development Mode
- Create a new identity from the local_fabric certificate authority
- Open Fabric Runtime Terminal
- Restart local_fabric

Debugging
- Go to the VS Code debug tab and select _'Debug Smart Contract'_ (This will install a debug package)
- Upgrade Smart Contract with the debug package
- Place a breakpoint on a line of code inside a transaction
- Submit the transaction via the debug toolbar button _(this should stop the code at the breakpoint)_. Add a new transaction, refresh debugging and confirm the new transaction is available for submitting

Remote gateway operations
- Add New Gateway
- Add New Wallet
- Associate the wallet with the gateway
- Add a new identity to the wallet via the certificate and privateKey method
- Connect and disconnect via the Fabric Gateways panel
- Edit gateway and edit wallet should open user settings
- export wallet

Tree operations
- Refresh each panel view
- Import and export a smart contract package
- Delete a package, gateway, identity and remove a wallet


**If any bugs are found, please check [here](https://github.com/IBM-Blockchain/blockchain-vscode-extension/issues?q=is%3Aopen+is%3Aissue+label%3Abug) before creating an issue.**

_Up to date as of v1.0.1_


