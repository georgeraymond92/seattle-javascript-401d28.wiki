# React Native-Advanced
React Native takes your JavaScript and uses that logic to interact with native code. In short: React Native exposes many native APIs to us.
##Deployment
React Native allows you to make apps using react and javascript that interface "natively" with mobile hardware. This bring a lot of wed developer to the app world because of the similarities. There are a few things that you will need in order to get started with iOS and Android development.
1. Apple Developer Account
- $100/yr
2. Google Developer Account
- $25

#### Checklist for Deployment

##### App Store

- Create a development account with apple (this can take some time for verification so do it early — $99/year)
- Add app icons to your app (I typically use this tool to generate all necessary sizes)
- Add splash screens to your app (I typically use this tool to generate all necessary sizes)
- Create a new explicit app id on developer.apple.com (this gives you more flexibility in the future rather than using a wildcard)
- Select your explicit app id as the bundle identifier in Xcode
- Create development and production certificates for your app (Fastlane match can help with this)
- Create development and production provisioning profiles for your app (Fastlane match can help with this)
- Create app in iTunes Connect
- Upload

##### Google Play Store

- Create Google Play Developer Account ($25)
- Add app icons to your app (I typically use this tool to generate all necessary sizes)
- Add splash screens to your app (I typically use this tool to generate all necessary sizes)
- Update the package name of your application
- Generate the Signed Production APK
- Create app in the Google Play Console
- Upload
