## 🚀 How to Add to Your FTC Project

To start logging FTC data in the `.wpilog` format:

1. **Add the JitPack repository** to your `TeamCode/build.gradle` below the android block:

   ```groovy
   android {
       // your existing config...
   }

   repositories {
       maven { url 'https://jitpack.io' }
   }
   ```

2. **Add the dependencies** inside the same `build.gradle`:

   ```groovy
   dependencies {
       implementation 'com.github.ori-coval.ftc-auto-logger:FtcWpiLogger:<version>'
       annotationProcessor 'com.github.ori-coval.ftc-auto-logger:logging-processor:<version>'
   }
   ```

   Replace `<version>` with the latest version shown below:  
   [![](https://jitpack.io/v/ori-coval/ftc-auto-logger.svg)](https://jitpack.io/#ori-coval/ftc-auto-logger)
