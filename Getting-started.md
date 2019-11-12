# Getting started with the Repo

## Installation

| WARNING: Do not use the npm command as this can mess things up later down the road. Please use Yarn |
| --- |

1. Clone the repo `git clone https://github.com/LambdaCouncil/frontend.git` and cd into it
2. Run `yarn` to install all dependencies
2. Run `yarn global add expo-cli`
3. Run `yarn start`
4. Download `Expo` on your phone
5. Scan the QR code or launch with your emulator
    * For iOS: Use the Camera app and a notification should appear, click it
    * For Android: Use the Expo app 

## Deployment

1. After `yarn start` in the browser tab there should be an option to `Publish or republish project`
2. Log into your expo account using `example` for the username and `123` as the password
3. Uncheck `Optimize Assets`
4. Click publish project

To access the project (make sure the phone has Expo installed):

* For iOS:
  1. Log into the Expo account you used for publishing
  2. Click on the Councils project
* For Android:
  1. During publishing there should have been a link provided like `https://expo.io/@lambdacouncils/councils.`
  2. Use that link to access the project