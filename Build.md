#### Build

##### From the web site

1. Build the optimized version of the source code using `npm run build`
2. Push the code to Github (here the usual release process takes place)
3. Connect to https://build.phonegap.com
4. Ensure Hydratation and Debug are ticked
5. Update the code, you can define the target branch, tag, etc.
6. Launch the build
7. If the app is already installed, just got back to the home screen (3 fingers taps) and update it. Otherwise scan the QR code and install it.

##### From the CLI

1. Get your authentication token
2. Authenticate against the build service : `npx pgb-cli login` (once)
3. Get the app id : `npx pgb-cli ls`
4. Build the app : `npx pgb-cli build APP_ID`
5. Download the packaged app : `npx pgb-cli download APP_ID Android .`


#### Signing

##### Apple

Profiles and keys have been generated. To add devices for testing please ask the maintainers.

##### Android

A certificate creates with the Java `keytool` has been generated.
##### Windows

### Publishing

> TBD
