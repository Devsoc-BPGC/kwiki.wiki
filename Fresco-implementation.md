## Steps to set up **Fresco**
Fresco’s image pipeline will load images from the network, local storage, or local resources. To save data and CPU, it has three levels of cache; two in memory and another in internal storage.  
[Link](http://frescolib.org/docs/index.html)

### Edit your build.gradle file. You must add the following line to the dependencies section:

`dependencies {`  
    `  // your app's other dependencies`    
    `  implementation 'com.facebook.fresco:fresco:1.9.0'`    
`}`  
### The following optional modules may also be added, depending on the needs of your app.
`
dependencies {`   

  // For animated GIF support    
  `implementation 'com.facebook.fresco:animated-gif:1.9.0'`  

  // For WebP support, including animated WebP   
  `implementation 'com.facebook.fresco:animated-webp:1.9.0'`  
  `implementation 'com.facebook.fresco:webpsupport:1.9.0'`   

  // For WebP support, without animations   
  `implementation 'com.facebook.fresco:webpsupport:1.9.0'`  

  // Provide the Android support library (you might already have this or a similar dependency)     
  `implementation 'com.android.support:support-core-utils:24.2.1'`  
`}`    

#### implementation only for android studio 3.0.+ use `compile` for 2.3.3 or less.  

### Fresco needs to be initialized. You should only do this 1 time, so placing the initialization in your Application is a good idea. An example for this would be:

`public class MyApplication extends Application {     `  
    `  @Override   `  
    `  public void onCreate() {   `  
        `  super.onCreate();   `  
        `  Fresco.initialize(this);   `  
    `  }`  
`}`  


### In the manifest  
`<uses-permission android:name="android.permission.INTERNET" />`   

### In your layout XML, add a custom namespace to the top-level element. This is needed to access the custom fresco: attributes which allows you to control how the image is loaded and displayed.


`<!-- Any valid element will do here -->`  
`<LinearLayout`  
    `  xmlns:android="http://schemas.android.com/apk/res/android"  `  
    `  xmlns:fresco="http://schemas.android.com/apk/res-auto"  `  
    `  android:layout_height="match_parent"  `  
    `  android:layout_width="match_parent"  `  
    `>`  

### Then add the SimpleDraweeView to the layout:

`<com.facebook.drawee.view.SimpleDraweeView  `  
    `  android:id="@+id/my_image_view"  `  
    `  android:layout_width="130dp"`  
    `  android:layout_height="130dp"`  
    `  fresco:placeholderImage="@drawable/my_drawable"`  
    `/>`  


### To show an image, you need only do this:

`Uri uri = Uri.parse("https://raw.githubusercontent.com/facebook/fresco/master/docs/static/logo.png");`  
`SimpleDraweeView draweeView = (SimpleDraweeView) findViewById(R.id.my_image_view);`  
`draweeView.setImageURI(uri);`  

### To add something new
* [Progress Bar](http://frescolib.org/docs/progress-bars.html)  
* [Rounded Corners](http://frescolib.org/docs/rounded-corners-and-circles.html)  
* [Advanced XML attributes](http://frescolib.org/docs/using-simpledraweeview.html)  
* [Progressive JPEGs](http://frescolib.org/docs/progressive-jpegs.html)  
* [Resizing](http://frescolib.org/docs/resizing.html)