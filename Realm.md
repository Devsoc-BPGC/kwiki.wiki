Realm is an easy to use Object Oriented Database. It can be used with almost minimal knowledge of database concepts.

## Installation
1. Add following to _project_ level `build.gradle` file.
```gradle
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath "io.realm:realm-gradle-plugin:5.1.0"
    }
}
```
2. Add following line to start of _app_ level `app/build.gradle` file.
```gradle
apply plugin: 'realm-android'
```
3. If not done earlier, crate an application class and add it to `AndroidManifest.xml` file.
> `MyApplication.java`
```java
public class MyApplication extends Application {
  @Override
  public void onCreate() {
    super.onCreate();
  }
}
```
> `AndroidManifest.xml`
```xml
<application
  android:name=".MyApplication"
  ...
/>
```
4. Initialise realm from application class created earlier.
```java
public class MyApplication extends Application {
  @Override
  public void onCreate() {
    super.onCreate();
    Realm.init(this);
  }
}
```

## Database Structure (aka schema)
In realm, the schema is defined by pure java classes which extend RealmObject class. These are known as Realm Models. This class can have following field types
- `boolean`
- `byte`
- `short`
- `int`
- `long`
- `float`
- `double`
- `String`
- `Date`
- `byte[]`

## Usage
1. Get a realm instance.
```java
Realm realm = Realm.getDefaultInstance();
```
> **Watch Out:** All objects whose reference depends on this instance variable get deleted when this variable is deleted. So make sure this variable is _visible_ from the scope it is used/referenced.

--- to be completed