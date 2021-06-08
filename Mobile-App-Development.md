# React-Native
React Native is an open-source mobile application framework created by Facebook. It is used to develop applications for Android, iOS, Web and UWP by enabling developers to use React along with native platform capabilities. Furthermore, an incomplete port for Qt also exists.

https://facebook.github.io/react-native/ 

## Updates
[2021-06-08] 
  - 0.64.2 updated ``` npx react-native upgrade ```
  - build dependency error ``` npm i --legacy-peer-deps ```

## Dev Environmemt (Android)

### How to setup Android on MacOS
#### Method 1) To use Homebrew
1) Install homebrew
   ```
   ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```
2) Install adb and Starting adb
   ```
   brew cask install android-platform-tools
   adb devices
   ```

#### Method 2) To install minimum SDK
1) Do the basic steps
   ```
   rm -rf ~/.android-sdk-macosx/
   cd ~/Downloads/
   unzip tools_r*-macosx.zip
   mkdir ~/.android-sdk-macosx
   mv tools/ ~/.android-sdk-macosx/tools
   ```

2) Run the SDK Manager
   ```
   sh ~/.android-sdk-macosx/tools/android
   ```

#### Method 3) To install Android Studio (recommended)
  * Install the Android Studio at https://developer.android.com/studio
  * Add the following lines to the end of ~/.bashrc or ~/.zshrc
   ```
   export ANDROID_HOME=/Users/$USER/Library/Android/sdk
   export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
   ```
   > Android SDK Path can be referred at 'Ppen' android studio > 'Configure' > 'SDK Manager' > 'Android SDK Location'

#### clean build
1) Clear the native build folders
   ```
   iOS: rm -rf ios/build
   Android: ./android/gradlew clean -p ./android/
   ```

2) delete watchman
   ```
   $ watchman watch-del-all
   ```

3) delete temporary files
   ```
   rm -rf $TMPDIR/react-*
   rm -rf $TMPDIR/npm-*
   rm -rf $TMPDIR/haste-*
   rm -rf $TMPDIR/metro-*
   rm -rf $TMPDIR/haste-map-react-native-packager-*
   ```

4) delete temporary files
   ```
   delete and reinstall node modules
   ```

5) delete and re-install CocoaPods, if any
   ```
   $ rm -rf ios/Pods
   $ cd ios
   $ pod cache clean --all
   ```

6) clean native build folders (as seen above)
   ```
   $ ./android/gradlew clean -p ./android/
   $ rm -rf ios/build
   ```

7) clean iOS simulator files, replace "appName" with your own
   ```
   $ rm -rf ~/Library/Developer/Xcode/DerivedData/appName-*
   ```

7) reset React Native cache
   ```
   $ npm start -- --reset-cache
   ```

***

### Build Tips
#### Migration to AndroidX
> https://developer.android.com/jetpack/androidx/migrate#migrate 
AndroidX is the open-source project that the Android team uses to develop, test, package, version and release libraries within Jetpack.

AndroidX is a major improvement to the original Android Support Library. Like the Support Library, AndroidX ships separately from the Android OS and provides backwards-compatibility across Android releases. AndroidX fully replaces the Support Library by providing feature parity and new libraries. In addition AndroidX includes the following features:

- The Support Library packages have been mapped into corresponding androidx.* packages.
- AndroidX packages are separately maintained and updated, using a strict Semantic Versioning starting with version 1.0.0. 
- All new Support Library development will occur in the AndroidX library.

1. Pre-requisite
* Android studio version should be Higher than 3.2
* TargetSDK verion and compliedSDK version should be 28 or greater

2. Migration Process
   1) Click Refactor from menu options in Android studio.
   2) Click Migrate to Android X from Refactor
   3) It will ask us to create a backup zip file and proceed with backup process. Click migrate
   4) Now this will show the refactor window with the list of all the files using android support libraries. Just click Do Refactor and relax.
   5) If error shows, do a 'Research' and 'Do Refactor' again.

Reference :
> https://developer.android.com/jetpack/androidx/migrate
https://medium.com/@nhkarthick/migrating-to-androidx-16a38dff42eb
https://www.youtube.com/watch?reload=9&v=0FZ_eUIsLTg

3. Post-migration error : 'package android.support.annotation does not exist'
   1) To automatically fix all android to androidx issues for React Native,(Prerequisite npx)
   2) Add the following two flags to true in your gradle.properties file at ProjectFolder/android/gradle.properties
   ```
   android.useAndroidX=true
   android.enableJetifier=true
   ```
   3) Execute
   ```  
   npm install --save-dev jetifier
   npx jetify
   npx react-native run-android
   ```

   4) In your package.json add the following to scripts
   ```
   "postinstall" : "npx jetify"
   ```

Reference :
> https://github.com/mikehardy/jetifier
https://stackoverflow.com/questions/40380519/error-package-com-android-annotations-does-not-exist
https://facebook.github.io/react-native/blog/2019/07/03/version-60#androidx-support

***

#### Old verions gradle is required

[Case]
Could not install Gradle distribution from 'https://services.gradle.org/distributions/gradle-2.1-all.zip'

[Solution]
Change to the latest gradle version at gradle-wrapper.properties
```
distributionUrl=https\://services.gradle.org/distributions/gradle-5.4.1-all.zip
```

Change classpath to the current AndroidStuiod version (e.g. 3.5.3 in Help menu of Android Studio)
```
Open your gradle-wrapper.properties and modify your distributionUrl to point to gradle-5.4.1-all.zip, i.e.

distributionUrl=https\://services.gradle.org/distributions/gradle-5.4.1-all.zip
Change classpath to 3.5.0
```
buildscript {
    repositories {
        google()
        jcenter()

    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.5.3'
        ...
    }
}
```


## Emulator / Test Devices
### Commands
1) device status check
```
$ adb devices
List of devices attached
LGM70022d1dd0e  device
```

### common error
1) app version mismatching between dev and prod version (e.g. test app tries to install again while Device has been installed with commercial app already.)
```
> Task :app:installDebug
Installing APK 'app-debug.apk' on 'LG-M700 - 8.1.0' for app:debug

> Task :app:installDebug FAILED

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:installDebug'.
> java.util.concurrent.ExecutionException: com.android.builder.testing.api.DeviceException: com.android.ddmlib.InstallException: INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package com.navienapp signatures do not match the previously installed version; ignoring!

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org
```

***

## Packages/Components 

### Package Installation
```
react-native init <app-name>
cd <app-name>
npm install react-native-animated-loader --save
npm i --save lottie-react-native
react-native link lottie-react-native
```

### Sample Code
```
import React, {Component} from 'react';
import {StyleSheet, View, Button} from 'react-native';
import AnimatedLoader from 'react-native-animated-loader';

export default class App extends Component {
  constructor(props) {
    super(props);
    this.state = {
      visible: false,
    };
  }

  handlePress = () => {
    setTimeout(() => {
      this.setState({
        visible: !this.state.visible,
      });
    }, 1000);
  };

  render() {
    const {visible} = this.state;

    return (
      <View style={styles.container}>
        <AnimatedLoader
          visible={visible}
          overlayColor="rgba(255,255,255,0.75)"
          animationStyle={styles.lottie}
          speed={1}
        />
        <Button title="press" onPress={this.handlePress} />
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
  },
  lottie: {
    width: 100,
    height: 100,
  },
});
```

### Amplify
#### AmplifyTheme
Theme Styles 
reference : https://github.com/aws-amplify/amplify-js/blob/master/packages/aws-amplify-react-native/src/AmplifyTheme.js
```
import { StyleSheet } from 'react-native';

// Colors
export const deepSquidInk = '#152939';
export const linkUnderlayColor = '#FFF';
export const errorIconColor = '#DD3F5B';

// Theme
export default StyleSheet.create({
    container: {
        flex: 1,
        flexDirection: 'column',
        alignItems: 'center',
        justifyContent: 'space-around',
        paddingTop: 20,
        width: '100%',
        backgroundColor: '#FFF',
    },
    section: {
        flex: 1,
        width: '100%',
        padding: 20,
    },
    sectionHeader: {
        width: '100%',
        marginBottom: 32
    },
    sectionHeaderText: {
        color: deepSquidInk,
        fontSize: 20,
        fontWeight: '500'
    },
    sectionFooter: {
        width: '100%',
        padding: 10,
        flexDirection: 'row',
        justifyContent: 'space-between',
        marginTop: 15,
        marginBottom: 20
    },
    sectionFooterLink: {
        fontSize: 14,
        color: '#ff9900',
        alignItems: 'baseline',
        textAlign: 'center'
    },
    navBar: {
        marginTop: 35,
        padding: 15,
        flexDirection:'row',
        justifyContent: 'flex-end',
        alignItems: 'center'
    },
    navButton: {
        marginLeft: 12,
        borderRadius: 4
    },
    cell: {
        flex: 1,
        width: '50%'
    },
    errorRow: {
        flexDirection: 'row',
        justifyContent: 'center'
    },
    errorRowText: {
        marginLeft: 10
    },
    photo: {
        width: '100%'
    },
    album: {
        width: '100%'
    },
    button: {
        backgroundColor: '#ff9900',
        alignItems: 'center',
        padding: 16,
    },
    buttonDisabled: {
        backgroundColor: '#ff990080',
        alignItems: 'center',
        padding: 16,
    },
    buttonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600'
    },
    formField: {
        marginBottom: 22
    },
    input: {
        padding: 16,
        borderWidth: 1,
        borderRadius: 3,
        borderColor: "#C4C4C4",
    },
    inputLabel: {
        marginBottom: 8
    },
    phoneContainer: {
        display: 'flex',
        flexDirection: 'row',
        alignItems: 'center',
    },
    phoneInput: {
        flex: 2,
        padding: 16,
        borderWidth: 1,
        borderRadius: 3,
        borderColor: "#C4C4C4",
    },
    picker: {
        flex: 1,
        height: 44,
    },
    pickerItem: {
        height: 44,
    },
});
```

#### Customising Amplify

```
yarn create react-app <App-name>
(or npm init react-app <app-name>, or npx create-react-app <app-name>)
mv ./<App-name>
amplify init

$ amplify init
Note: It is recommended to run this command from the root of your app directory
> Enter a name for the project awsamplify
> Enter a name for the environment apidev
> Choose your default editor: Visual Studio Code
> Choose the type of app that you're building android
Please tell us about your project
> Where is your Res directory:  app/src/main/res
Using default provider  awscloudformation

For more information on AWS Profiles, see:
https://docs.aws.amazon.com/cli/latest/userguide/cli-multiple-profiles.html

> Do you want to use an AWS profile? Yes
> Please choose the profile you want to use default
/ Initializing project in the cloud...
:

```

## Services 

### Push Notification
Push notifications are small messages that can reach audiences anywhere and anytime. While pop-ups appear only when audiences are on the site they belong to, push messages are independent of sites. They are associated with web browsers and apps.

#### General
1) Install npm 'react-native-push-notification' library
```
npm install --save react-native-push-notification or yarn add react-native-push-notification
react-native link react-native-push-notification
```
2) Open the Xcode project located in the “ios” directory of the app project.
3) Sign in into Xcode with an Apple ID that has paid enrollment in the Apple Developer Program by clicking “Xcode” and selecting “Preferences”. At the top of the window select Accounts. Click on the “+” on the lower left corner and select “Apple ID” as the type of account. (* required for publishing app to app store)
4) Navigate to general settings for your project by main project file (the one that represents the .xcodeproj with the blue icon) in the Project Navigator.
5) Allow Xcode to automatically manage signing. Repeat this step for the Tests target in your project.
6) Navigate back to the general settings for your project and click on “Capabilities”. Toggle the switch for “Push Notifications” to “ON”.
7) Right click on “Libraries” in the Project Navigator. Click “Add Files to [Project Name]” and add “node_modules/react-native/Libraries/PushNotificationIOS/RCTPushNotification.xcodeproj” (or Drag and Drop the 'RCTPushNotification.xcodeproj' to Libraries.
8) Navigate to general settings for your project then select “Build Phases” -> Under “Link Binary With Libraries” drag in “libRCTPushNotification.a”  from “Libraries/RCTPushNotification.xcodeproj/Products/”
9) Add #import <React/RCTPushNotificationManager.h> to the top of “AppDelegate.m”.
In your AppDelegate implementation register for notifications and handle notification events.
```
// Required to register for notifications
 - (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings
 {
  [RCTPushNotificationManager didRegisterUserNotificationSettings:notificationSettings];
 }
 // Required for the register event.
 - (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken
 {
  [RCTPushNotificationManager didRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
 }
 // Required for the notification event. You must call the completion handler after handling the remote notification.
 - (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo
                                                        fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler
 {
   [RCTPushNotificationManager didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
 }
 // Required for the registrationError event.
 - (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error
 {
  [RCTPushNotificationManager didFailToRegisterForRemoteNotificationsWithError:error];
 }
 // Required for the localNotification event.
 - (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification
 {
  [RCTPushNotificationManager didReceiveLocalNotification:notification];
 }
```

Reference: 
> https://github.com/zo0r/react-native-push-notification

#### For IOS
1) install the '@react-native-coummunity' library
```
yarn add @react-native-community/push-notification-ios
or
npm install --save @react-native-community/push-notification-ios

react-native link @react-native-community/push-notification-ios
```
2) Add the following to your Project: node_modules/@react-native-community/push-notification-ios/ios/PushNotificationIOS.xcodeproj
3) Add the following to Link Binary With Libraries: libRNCPushNotificationIOS.a from “Libraries/libRNCPushNotificationIOS.xcodeproj/Products/”
  (* remove “libRCTPushNotification.a” from the 'Link Binary with Libraries')
4) Finally, to enable support for notification and register events you need to augment your AppDelegate:  AppDelegate.m
```
#import <RNCPushNotificationIOS.h>
// Required to register for notifications
- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings
{
  [RNCPushNotificationIOS didRegisterUserNotificationSettings:notificationSettings];
}
// Required for the register event.
- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken
{
  [RNCPushNotificationIOS didRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
}
// Required for the notification event. You must call the completion handler after handling the remote notification.
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo
fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler
{
  [RNCPushNotificationIOS didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
}
// Required for the registrationError event.
- (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error
{
  [RNCPushNotificationIOS didFailToRegisterForRemoteNotificationsWithError:error];
}
// Required for the localNotification event.
- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification
{
  [RNCPushNotificationIOS didReceiveLocalNotification:notification];
}
```

5) Migrating from the core react-native module
This module was created when the PushNotificationIOS was split out from the core of React Native. To migrate to this module you need to follow the installation instructions above and then change you imports from:
```
import { PushNotificationIOS } from "react-native";
to:

import PushNotificationIOS from "@react-native-community/push-notification-ios";
```

Reference:
> https://github.com/react-native-community/react-native-push-notification-ios
https://hackernoon.com/complete-guide-receive-push-notifications-in-react-native-ios-app-38b1ec5b1b15

#### For Android

in case of error of Gradle dependency
`./gradlew clean build`

# App Publishing (Android App)

## Prepare for release
### 1. Turn off logging and debugging
1) Go to `android/app/src/debug/AndroidManifest.xml` and set the `android:debuggable` attribute to false
    ``` xml
    :
    <application 
      android:usesCleartextTraffic="true" 
      android:debuggable="false"
      tools:targetApi="28" 
      tools:ignore="GoogleAppIndexingWarning"
    />
    :
    ```
2) Go to `android/app/src/main/AndroidManifest.xml` and set the `android:debuggable="false"` to false

### 2. Minimise the build file and complication of outcome 
Go to <android/app/build.gradle> and set the below two attributes to false
``` gradle
def enableSeparateBuildPerCPUArchitecture = true
/**
 * Run Proguard to shrink the Java bytecode in release builds.
 */
def enableProguardInReleaseBuilds = true

```

[Bundle Build] : more benefits as a single release to cover every devices apks.
### 3. Building a self signed APK for Google Play
1) Open the project on Android Studio with the 'android' folder of the react-native app directory
2) in Android Studio, Go to Build > Generate signed bundle / APK
3) Select Bundle and click Next
4) Key store path : /Users/albert/_proj/navien/navienapp/android/app/navienapp.keystore
5) Key store Password : hxPxxxxxxx
6) Key alias : key0
7) Key Password : hxPxxxxxxx
8) Encryped key export path : /Users/albert/_proj/navien/navienapp/keystores
9) Next -> Release -> Next
10) on Top Menu, Build -> Build Bundle(s)/APK(s) -> Build Bundle(s)
11) you can see the bundle outcome in the location: project folder -> android/app/build/outputs/bundle/release/app-release.aab 

> The keystore file has to be in the android/app folder.
> check a 'signingConfig' in the android/app/build.gradle file.
  ```gradle
  buildTypes {
    release {
        // other settings
        signingConfig signingConfigs.release
    }
  }

  signingConfigs {
    release {
        //if (project.hasProperty('MYAPP_RELEASE_STORE_FILE')) {
            storeFile file("xxx.keystore")
            storePassword "****"
            keyAlias "key0"
            keyPassword "****"
       // }
    }
  }
  ```
> if you're using a variable to set key related informations, please put them on android/gradle.properties

[OR APK build]
### 3. Building a self signed APK for Google Play
1) Open the project on Android Studio with the 'android' folder of the react-native app directory
2) in Android Studio, Go to Build > Generate signed bundle / APK
3) Select APK and click Next
4) Under Key store path click Create new
5) Choose a path like *[any personal path in your local build system]*/keystores/android.jks
6) Choose passwords for the keystore and key
7) Enter the certificate information (note: this won’t be displayed in the app, just the certificate)
8) if you get an error: `“Your app is using permissions that require a privacy policy”`, add the tag and permission code to the manifest element of the file: android/app/src/main/AndroidManifest.xml
``` xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
+  xmlns:tools="http://schemas.android.com/tools"
  package="com.navienapp">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO"/>
+   <uses-permission tools:node="remove" android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
:
```
> in order to avoid an error for CAMERA and RECORD_AUDIO permission, the privacy policy url on the 'store listing' should be set
9) Click OK and click Next. Select both the V1 and the V2 signature version and click Finish
10) A build will create an 'release' directory and both of apk files: `app-x86-release.apk` and `app-armeabi-v7a-release.apk` inside of the folder 'android/app/release'

## Errors
### Out of memory
Out of memory: Java heap space. Configure Gradle memory settings using '-Xmx' JVM option (e.g. '-Xmx2048m'.) Please fix the project's Gradle settings.
> add 'org.gradle.jvmargs=-Xmx2000m' into android/gradle.properties file

### Keystore file not set 
Keystore file not set for signing config release
> please see the above to set buildType and signingConfig for keystore


## Release on Play Store
### 1. Setup 'Play Console'
in order to test the app with a group or a Google Play user
1) Create Google account (e.g. 'username@gmail.com')
2) Create Google Play Console with payment ($25)
3) Sign-in to 'Play Console'
4) select 'setting' -> 'Manage email lists' -> 'Create new list'
5) Type a name to identify your list of testers.
     > *Users need a Google Account (@gmail.com) or a Google Apps account to join a test.*
6) select 'create new list'

### 2. Release the app
in order to test the app with a group or a Google Play user
Create New App with the Title in https://play.google.com/apps/publish 
1) 'Store listing' : set-up with the below mandatory fields
    - Short/Full Description
    - Graphic Assets (Icon: 512 x 512)
    - Screenshots (two representative images: 320~3840px per any side)
    - Application Type
    - Category
    - Contact Detail (Email)
    - Privacy Policy
   Save Draft and then check any missing field to turn the check box on 'Store listing' menu to green 
2) 'App Release' : Select 'Manage' on 'Internal Test'-> 'Create Release' -> Continue -> Accept on the T&Cs -> Release Name -> upload all apk files from the 'android/app/release' -> save
3) 'Content Rating' : Continue -> Select 'Utility' -> tick all 'No' for the questionnaires to ask to include any harmful contents -> save -> calculating rating -> apply rating
4) 'Pricing & Distribution' : Select 'Free' option -> No Ads -> Select simply the all country availability option -> tick the 'marketing opt-out', 'content guideline', and 'US exports law' -> save
5) 'App content' : select '18+' target age -> check 'Your app doesn't appeal to children' -> Email address -> Submit to be reviewed by Google

> All completed shows 'Ready to publish' message on the App main dashboard

6) Select 'App' -> Go to 'App Release' menu again -> Review -> Roll out
7) Select the tester registered, and add more testers if necessarily.

