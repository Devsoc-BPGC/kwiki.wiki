It can be used as small local storage of data in the form of a **key value pair**.

## Usage

```java
   // name of the file in which data is saved
   // can use multiple files in 1 app
   public static final String MY_PREFS_NAME = "MyPrefsFile";

   // get shared preference instance
   SharedPreferences prefs = getSharedPreferences(MY_PREFS_NAME, MODE_PRIVATE);

   // writing data
   SharedPreferences.Editor editor = prefs.edit();
   editor.putString("name", "Elena");
   editor.putInt("id", 12);
   editor.apply();

   // retrieving data from preference
   String name = prefs.getString("name", "" /* default value if data not available*/);

```

## Documentation links
1. [Android Developer Training Article](https://developer.android.com/training/data-storage/shared-preferences.html)
2. [Documentation](https://developer.android.com/reference/android/content/SharedPreferences.html)
3. [Stackoverflow](https://stackoverflow.com/a/23024962/7089605)  
4. [Example](https://www.tutorialspoint.com/android/android_shared_preferences.htm)  
