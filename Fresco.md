Fresco can be used to load images images from the internet, local storage, or local resources. It uses advanced features like multi level caching to save data, storage and CPU computation.

[Documentation](http://frescolib.org/docs/index.html)

## Setup
1. Add dependencies

**`app/build.gradle`**

```gradle
dependencies {
      // your app's other dependencies
      implementation 'com.facebook.fresco:fresco:1.9.0'
      // optional modules depending on the needs of your app.
      // For animated GIF support    
      implementation 'com.facebook.fresco:animated-gif:1.9.0'

      // For WebP support, including animated WebP   
      implementation 'com.facebook.fresco:animated-webp:1.9.0'
      implementation 'com.facebook.fresco:webpsupport:1.9.0'

      // For WebP support, without animations   
      implementation 'com.facebook.fresco:webpsupport:1.9.0'

     // Provide the Android support library (you might already have this or a similar dependency)     
     implementation 'com.android.support:support-core-utils:24.2.1'
}
```

> **Note**
> For android studio older than 2.3.3 replace `implementation` by `compile`.

2. Fresco needs to be initialized. You should only do this 1 time, so placing the initialization in your Application class is a good idea. An example for this would be:

**`MyApplication.java`**

```java
public class MyApplication extends Application {
      @Override
      public void onCreate() {
          super.onCreate();
          Fresco.initialize(this);
      }
}
```




**`AndroidManifest.xml`**

```xml
<uses-permission android:name="android.permission.INTERNET" />
<application
    android:name=".MyApplication"
```


## Usage
1. Add `SimpleDraweeView` instead of `ImageView` in layout. The attribute `placeholderImage` lets you specify an image to be displayed while the original image not downloaded from internet.

**`YourLayout.xml`**
```xml
<com.facebook.drawee.view.SimpleDraweeView
    xmlns:fresco="http://schemas.android.com/apk/res-auto"
    fresco:placeholderImage="@drawable/my_drawable"
    />
```

2. Specify the url of image.

**`YourActivity.java`**
```java
// initiate view
SimpleDraweeView draweeView = (SimpleDraweeView) findViewById(R.id.my_image_view);

Uri uri = Uri.parse("https://example.com/image.png");
draweeView.setImageURI(uri);
```


### More Options
* [Progress Bar](http://frescolib.org/docs/progress-bars.html)  
* [Rounded Corners](http://frescolib.org/docs/rounded-corners-and-circles.html)  
* [Advanced XML attributes](http://frescolib.org/docs/using-simpledraweeview.html)  
* [Progressive JPEGs](http://frescolib.org/docs/progressive-jpegs.html)  
* [Resizing](http://frescolib.org/docs/resizing.html)