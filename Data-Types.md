## Data Types
A variable must be declared with the data type because C# is a strongly-typed language.

The data type tells the C# compiler what kind of value a variable can hold. C# includes many in-built data types for different kinds of data, e.g. String, number, float, decimal, etc.

## Dictionaries 

Dictionaries are collection of key value pairs and appear to be similar to a Hash in Ruby.

### Initialising empty dictionary:

```
IDictionary<int, string> dict = new Dictionary<int, string>();

//or

Dictionary<int, string> dict = new Dictionary<int, string>();
```
It is recommended to program to the interface rather than to the class. So, use `IDictionary<TKey, TValue>` type variable to initialise a dictionary object.

### Initialise a pre-populated dictionary

```
IDictionary<int, string> dict = new Dictionary<int, string>()
  {
      {1,"One"},
      {2, "Two"},
      {3,"Three"}
  };
```

### Add element to dictionary
Use the add method to add to a dictionary once it is declared:

```
IDictionary<int, string> dict = new Dictionary<int, string>();
dict.Add(1,"One");
dict.Add(2,"Two");
dict.Add(3,"Three");
```

The following is also valid:

```
dict.Add(new KeyValuePair<int, string>(1, "One"));
dict.Add(new KeyValuePair<int, string>(2, "Two"));
```

### Accessing dictionary elements
Dictionary elements can be accessed by many ways e.g. foreach, for loop or indexer.

Dictionary can be used like an array to access its individual elements. Specify key (not index) to get a value from a dictionary using indexer like an array:

```
Console.WriteLine(dict[1]); //returns One
Console.WriteLine(dict[2]); // returns Two
```

If you are not sure about the key then use the TryGetValue() method. The TryGetValue() method will return false if it could not found keys instead of throwing an exception.

```
if(dict.TryGetValue(4, out result))
{
    Console.WriteLine(result);
}
else
{
    Console.WriteLine("Could not find the specified key.");
}

### Removing dictionary elements
You can remove elements from a dictionary using the `Remove` method, referencing the key, as in the below example:
```
dict.Remove(1); // removes the item which has 1 as a key