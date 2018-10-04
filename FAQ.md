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