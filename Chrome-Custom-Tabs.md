Chrome Custom Tabs open links in Chrome Browser without having to close app and also lets you heavily customize its UI such as Toolbar color, Action buttons, Custom menu items, Custom in/out animations and Bottom toolbar.

## Setup
1. Add Dependency
**`app/build.gradle`**
```gradle
dependencies {
    //...
    compile 'com.android.support:customtabs:27.1.1'
}
```

> **Note :** Custom Tab is provided as a support library, hence its version must be same as that of other support libraries. More [here](https://developer.android.com/topic/libraries/support-library/setup.html)

## Usage
The initialization and launching of tabs is documented [here](https://developer.chrome.com/multidevice/android/customtabs). However, a more convenient way is to create a separate Browser utility class which abstracts away unnecessary details as well as implements default values so that tabs have same UI in whole app.

A (well documented) example is provided [here](https://raw.githubusercontent.com/MobileApplicationsClub/kwiki/master/Chrome%20Custom%20Tabs/Browser.java). Just copy it to your project and tweak it for your use or use right away :smirk: 

## Further Reading
1. [Documentation](https://developer.chrome.com/multidevice/android/customtabs)