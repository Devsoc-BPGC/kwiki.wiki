Realm is an easy to use Object Oriented Database. It can be used with almost minimal knowledge of database concepts.

## Installation
1. Add following to _project_ level `build.gradle` file.
```gradle
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath "io.realm:realm-gradle-plugin:5.2.0"
    }
}
```
2. Add following line to start of _app_ level `app/build.gradle` file.
```gradle
apply plugin: 'realm-android'
```
3. If not done earlier, create an application class and add it to `AndroidManifest.xml` file.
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

## Models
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
- A model (class which inherits `RealmObject`)
- `RealmList` (list) of above types. 

### Required Fields
Annotate a field as `@Required` to disallow null values.

### Primary Keys
To mark a field as a model’s primary key, use the annotation `@PrimaryKey`. The field type must either be a string or an integer number. Realm doesn’t support compound keys, i.e., using multiple fields as a single primary key. Using primary keys makes it possible to use the copyToRealmOrUpdate or insertOrUpdate methods. These looks for an object with a given primary key, and either updates it (if an object with that key already exists) or creates it (if the key does not exist). 

### Indexing properties
Annotate a field with `@Index` for faster reads (at the cost of slightly slow writes and slightly larger database size). Applicable for only `String`, `byte`, `short`, `int`, `long`, `boolean` and `Date` fields.

## Queries
> All fetches (including queries) are lazy in Realm, and the data is never copied.

- First, start with name of model.
```java
RealmQuery<User> query = realm.where(User.class);
```
- Lastly, execute the query by `findAll()`, `findAllAsync()` or `findFirst()` method.

In between, filter your query by following tools- 

### Filtering
The `where` method starts a `RealmQuery` by specifying a model. The filter criteria is specified with predicate methods, most of which have self-explanatory names (e.g., `equalTo`). A predicate always takes a field name as its first argument.

Not all predicates can be used with all field types, see [RealmQuery documentation](https://realm.io/docs/java/5.1.0/api/io/realm/RealmQuery.html) for exact details.

### Logical operators
Conditions are implicitly joined with logical **and**. Logical **or** joins must be applied explicitly using `or`. You can also group conditions using `beginGroup` and `endGroup` to specify order of evaluation:
```java
RealmResults<User> r = realm.where(User.class)
                            .greaterThan("age", 10)  // implicit AND
                            .beginGroup()
                                .equalTo("name", "Peter")
                                .or()
                                .contains("name", "Jo")
                            .endGroup()
                            .findAll();
```
Negate conditions with `not`. You can use the `not` operator with `beginGroup`/`endGroup` to negate sub-conditions only. If you wanted to all find users who are not named “Peter” or “Jo,” the query could be:
```java
RealmResults<User> r = realm.where(User.class)
                           .not()
                           .beginGroup()
                                .equalTo("name", "Peter")
                                .or()
                                .contains("name", "Jo")
                            .endGroup()
                            .findAll();
```
### Sorting
You can define how the results should be sorted when doing the query with the `sort` method.
```java
RealmResults<User> result = realm.where(User.class).sort("age").findAll();
```
Or you can sort any results already retrieved by Realm:
```java
result = result.sort("age"); // Sort ascending
result = result.sort("age", Sort.DESCENDING);
```
Sorts are ascending by default; to change that, use `Sort.DESCENDING` as the second argument.

### Unique values
To return only unique values, use the `distinct` predicate. For example, to find out how many different names you have in your Realm:
```java
RealmResults<Person> unique = realm.where(Person.class).distinct("name").findAll();
```
> You can only call distinct on integer and string fields

### Chaining queries
You can run additional queries on result sets:
```java
RealmResults<Person> teenagers = realm.where(Person.class).between("age", 13, 20).findAll();
Person firstJohn = teenagers.where().equalTo("name", "John").findFirst();
```
You can also chain queries on child objects as well. Assume the above Person object has a list of Dog objects.
```java
public class Dog extends RealmObject {
    private int age;
    // getters & setters ...
}

public class Person extends RealmObject {
    private int age;
    private RealmList<Dog> dogs;
    // getters & setters ...
}
```
You can query for all people between the age of 13 and 20 who have at least one dog which is one year old:
```java
RealmResults<Person> teensWithPups = realm.where(Person.class).between("age", 13, 20).equalTo("dogs.age", 1).findAll();
```
> Yes!, we can query based on subField of member field and so on using the `.` operator.

## Deletion
You can delete the results of a query from the Realm:
```java
// obtain the results of a query
final RealmResults<Dog> results = realm.where(Dog.class).findAll();

// All changes to data must happen in a transaction
realm.executeTransaction(new Realm.Transaction() {
    @Override
    public void execute(Realm realm) {
        // remove single match
        results.deleteFirstFromRealm();
        results.deleteLastFromRealm();

        // remove a single object
        Dog dog = results.get(5);
        dog.deleteFromRealm();

        // Delete all matches
        results.deleteAllFromRealm();
    }
});
```

## Using RealmObjects
RealmObjects are live, auto-updating views into the underlying data; you never have to refresh objects. Changes to objects are instantly reflected in query results.
```java
realm.executeTransaction(new Realm.Transaction() {
    @Override
    public void execute(Realm realm) {
        Dog myDog = realm.createObject(Dog.class);
        myDog.setName("Fido");
        myDog.setAge(1);
    }
});
Dog myDog = realm.where(Dog.class).equalTo("age", 1).findFirst();

realm.executeTransaction(new Realm.Transaction() {
    @Override
    public void execute(Realm realm) {
        Dog myPuppy = realm.where(Dog.class).equalTo("age", 1).findFirst();
        myPuppy.setAge(2);
    }
});

myDog.getAge(); // => 2
```
> RealmResults are only available on thread that has the `realm` instance. To pass it between threads, use the `copyFromRealm()` Also, see following

It is possible to use a RealmObject almost like a POJO. Extend your class from `RealmObject`. You can let the fields be `public`, and can use simple assignments instead of setters and getters.
```java
public class Dog extends RealmObject {
    public String name;
    public int age;
}
```
You can use Dog like any other class: you can add logic to your getter and setter methods (for example, for validation), and you can add any custom methods you wish.

To add your Dog object to a Realm, use the `createObject` or `copyToRealm` methods:
```java
realm.executeTransaction(new Realm.Transaction() {
    @Overrride
    public void execute(Realm realm) {
        Dog dog = realm.createObject(Dog.class);
        dog.name = "Fido";
        dog.age  = 5;
    }
};
```

### What is the difference between a normal Java object and a Realm object?
The main difference is that a normal Java object contains its own data while a Realm object doesn’t contain data but get or set the properties directly in the database.

Instances of Realm objects can be either managed or unmanaged.

Managed objects are persisted in Realm, are always up to date and thread confined. They are generally more lightweight than the unmanaged version as they take up less space on the Java heap.
Unmanaged objects are just like ordinary Java objects, they are not persisted and they will not be updated automatically. They can be moved freely across threads.
It is possible to convert between the two states using `Realm.copyToRealm` and `Realm.copyFromRealm`.

## Realm notifications
Your UI can get notified of changes in a Realm by adding a listener, which is executed whenever the Realm is changed:
```java
public class MyActivity extends Activity {
    private Realm realm;
    private RealmChangeListener realmListener;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      realm = Realm.getDefaultInstance();
      realmListener = new RealmChangeListener() {
        @Override
        public void onChange(Realm realm) {
            // ... do something with the updates (UI, etc.) ...
        }};
      realm.addChangeListener(realmListener);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        // Remove the listener.
        realm.removeChangeListener(realmListener);
        // Close the Realm instance.
        realm.close();
    }
}
```
A listener on a Realm receives the entire changed Realm.

Add your doubts, suggestions, bugs to following section.
## Doubts
1. How to edit the wiki?

## Reference and Read More
This article is heavily copied from the official Realm [documentation](https://realm.io/docs/java/latest). Always consult it for advanced and updated info.

### Read More 
1. https://realm.io/docs/java/latest#migrations
2. https://realm.io/docs/java/latest#encryption
3. https://realm.io/docs/java/latest#other-libraries
4. https://realm.io/docs/java/latest#best-practices
5. https://realm.io/docs/java/latest#current-limitations
6. https://realm.io/docs/java/latest#faq
7. https://realm.io/docs/java/5.1.0/api/