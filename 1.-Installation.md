 ## a) Add it in your root build.gradle at the end of repositories

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

## b) Add the dependency

```
dependencies {
    implementation 'com.github.nihatalim:richcycler:v1.0.1'
    // You need to add basic recyclerview and cardview dependencies. DO NOT FORGOT THAT.
}
```