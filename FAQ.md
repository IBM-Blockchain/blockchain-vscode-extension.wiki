# Common Issues

## Problem - EACCES: permission denied
```
Installing generator-fabric
ChildProcessError: Command failed: npm install -g generator-fabric
npm WARN checkPermissions Missing write access to /usr/local/lib/node_modules
npm ERR! path /usr/local/lib/node_modules
npm ERR! code EACCES
npm ERR! errno -13
npm ERR! syscall access
npm ERR! Error: EACCES: permission denied, access '/usr/local/lib/node_modules'
npm ERR!  { Error: EACCES: permission denied, access '/usr/local/lib/node_modules'
npm ERR!   stack: 'Error: EACCES: permission denied, access \'/usr/local/lib/node_modules\'',
npm ERR!   errno: -13,
npm ERR!   code: 'EACCES',
npm ERR!   syscall: 'access',
npm ERR!   path: '/usr/local/lib/node_modules' }
npm ERR! 
npm ERR! Please try running this command again as root/Administrator.
```

## Resolution
- Node was installed using root which causes this issue.

- Uninstall node and reinstall WITHOUT using a root user.

- We recommend install Node and npm using the ['Node Version Manager'](https://github.com/creationix/nvm)

## Problem - Instantiating message doesn't go away
When instantiating a smart contract on a channel sometimes the message doesn't go away. This is due to a problem with the event handler, the issue can be viewed [here](https://jira.hyperledger.org/browse/FABN-954?page=com.atlassian.jira.plugin.system.issuetabpanels%3Aall-tabpanel). 

## Resolution
If you refresh the Blockchain connections tree you should see the instantiated smart contract. If this is the case then you can just close the message saying it is still instantiating. If you don't see the instantiated smart contract then you should view the peer logs to check for any errors that may have happened