




## Android Studio Build Issue
### Old verions gradle is required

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