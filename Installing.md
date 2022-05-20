# Installing

A plan for releasing to a maven repo is on the way, but in the mean time, you can

1. Use the jar found in the Releases section
2. Use git submodules
3. Get from our repository

**_Github Packages is no longer used for this project, the package found may be out of date. Use at your own risk._**

# Gradle Instructions

```groovy
repositories {
    ...

    maven {url = "https://repo.repsy.io/mvn/michaell4438/jlooping"}
}

dependencies {
    ...

    implementation 'com.michaell:jlooping:+'
}
```