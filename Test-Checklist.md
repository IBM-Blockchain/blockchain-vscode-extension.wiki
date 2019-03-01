### **Before a new release we MUST do the following:**

_(Teardown local_fabric)_

_(Run some of the commands using the Command Palette and others using the UI)_

1. Create a Smart Contract Project
2. Package Smart Contract
3. Start the Local Fabric. Confirm the ports listed under 'fabric_runtime' in the User Settings correctly match the associated docker images
4. Install Smart Contract
5. Instantiate Smart Contract _(calling the function 'instantiate' with no arguments)_
6. Connect to local_fabric in the 'Fabric Gateways' panel and Submit a transaction
7. Generate Tests & Run them
8. Update the version of the smart contract and Upgrade Smart Contract from 'Open Project' _(calling the function 'instantiate' with no arguments)_
9. Export Connection Details _(keep a note of the path)_
10. Toggle the Local Fabric peer to use Development Mode
11. Go to the VS Code debug tab and select _'Debug Smart Contract'_ (This will install a debug package)
12. Upgrade Smart Contract with the debug package
13. Place a breakpoint on a `console.log` in the smart contract code _(for either `transaction1` or `transaction2`)_
14. Submit the transaction _(this should stop the code at the breakpoint)_. Add a new transaction, refresh debugging and confirm the new transaction is available for submitting


15. Add New Gateway
16. Add Connection Profile _(using exported Local Fabric connection profile)_
17. Use an existing wallet on the file system _(exported Local Fabric wallet)_
18. Try to connect to new gateway
19. Edit Gateway should open User Settings
20. Disconnect and Delete the Gateway


21. Open Fabric Runtime Terminal


22. Select a Sample from the Home page
23. Clone the Sample repository
24. Open a contract or application and 'Add to Workspace'


25. Stop Local Fabric runtime
26. Teardown Fabric runtime


**If any bugs are found, please check [here](https://github.com/IBM-Blockchain/blockchain-vscode-extension/issues?q=is%3Aopen+is%3Aissue+label%3Abug) before creating an issue.**


