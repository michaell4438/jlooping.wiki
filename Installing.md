# Installing

A plan for releasing to a maven repo is on the way, but in the mean time, you can

1. Build from scratch
2. Use git submodules
3. Get from our repository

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