Welcome to the Nanorep-SearchSDK wiki!



GRADLE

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