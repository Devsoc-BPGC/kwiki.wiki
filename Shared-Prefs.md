## How to implement Shared preferences 
It can be used as small local storage of data, in the form of a **key value pair**.  

### Using it
`// MY_PREFS_NAME - a static String variable like: `    
`   public static final String MY_PREFS_NAME = "MyPrefsFile";` 
#### Setting values in Preference:
Set the key and corresponding value anywhere in the flow of your app.   
`SharedPreferences.Editor editor = getSharedPreferences(MY_PREFS_NAME, MODE_PRIVATE).edit();`  
 `editor.putString("name", "Elena");`  
 `editor.putInt("idName", 12);`  
 `editor.apply();`  

#### Retrieve data from preference:  
Use the key to retrive the required data(value), anywhere in the flow of your app.  
`SharedPreferences prefs = getSharedPreferences(MY_PREFS_NAME, MODE_PRIVATE); `  
`String restoredText = prefs.getString("text", null);`  
`if (restoredText != null) {`  
  `String name = prefs.getString("name", "No name defined");//"No name defined" is the default value.`  
  `int idName = prefs.getInt("idName", 0); //0 is the default value.`  
`}`  

### Documentation links
[Official docs](https://developer.android.com/training/data-storage/shared-preferences.html#java)  
[Stackoverflow](https://stackoverflow.com/a/23024962/7089605)  
[Example](https://www.tutorialspoint.com/android/android_shared_preferences.htm)  
