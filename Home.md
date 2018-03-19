Welcome to the Nanorep-SearchSDK wiki!



GRADLE
In the Project gradle:
```
buildscript {
    repositories {
        google()
        jcenter()
        maven {
            url 'https://dl.bintray.com/nanorep/maven/'
        }
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.0.1'
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

subprojects {
    tasks.withType(Javadoc).all { enabled = false }
}

allprojects {
    repositories {
        google()
        jcenter()
        maven {
            url 'https://dl.bintray.com/nanorep/maven/'
        }
    }
}



task clean(type: Delete) {
    delete rootProject.buildDir
}
```



Then in the app gradle:
```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 26
    defaultConfig {
        applicationId "pablorovelo.com.search_example"
        minSdkVersion 27
        targetSdkVersion 26
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.nanorep.search:ui:1.7.4'
    compile 'com.android.support:design:26.1.0'
}
```
