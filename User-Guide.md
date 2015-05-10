## User Guide

### Integration

The lib is available on Maven Central, you can find it with [Gradle, please]

```gradle
dependencies {
    compile 'com.github.dmytrodanylyk.realm-browser:0.0.1'
}
```

**Note:** Realm Browser must be launched from your application

### Usage

Sample below is available in [sample project](https://github.com/dmytrodanylyk/realm-browser/tree/master/app)

**Step 1**

Initialize Realm Browser model list using method below. Those are all classes which you want to see in Realm Browser. This classes must extends `RealmObject`.

```java
RealmBrowser.getInstance().addRealmModel(User.class, Address.class,
                RealmString.class, Contact.class);
```