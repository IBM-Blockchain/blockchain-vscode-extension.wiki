* Tell the team to pause master merging
* Update the Changelog with changes since last release
* Create a VSIX from master and complete test checklist. This can be done by either running the following:
```
lerna run createModule
cd ./packages/blockchain-extension
npm install ../blockchain-wallet/ibm-blockchain-platform-wallet-*.tgz
npm install ../blockchain-environment-v1/ibm-blockchain-platform-environment-v1-*.tgz
npm install ../blockchain-ui/ibm-blockchain-platform-ui-*.tgz
npm install ../blockchain-common/ibm-blockchain-platform-common-*.tgz
npm install ../blockchain-gateway-v1/ibm-blockchain-platform-gateway-v1-*.tgz
npm run package
```
OR, the VSIX artefact can be retrieved from the last Azure PR - which should be the Changelog.
* Get a Conga Comic off Ed
* [Upload conga comic](https://github.com/congacomic/congacomic.github.io)
* Check the README image is still corect.
* Create a draft release with the comic and the changelog
* Note down the number of installs and downloads
* Release!
* Ensure the Azure deploy step ran
* Check whether we have added or updated our telemetry and inform team
* Talk about it on #ibp-vscode-extension
* Check the automatic version bump worked
* Team PR merging can resume :)
* Inform support team of features, enhancements and bug fixes.

_Up to date as of v1.0.17_