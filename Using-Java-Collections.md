## 1. Which collection should I use for solving a problem?
To know which kind of collection (`List`, `Set`, `Map`, `Queue`, etc) is appropriate to solve the problem, you should figure out the characteristics and behaviors of each and the differences among them.

You also need to know the pros and cons of each concrete implementation (`ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, etc).
Basically, you decide to choose a collection by answering the following questions:
* Does it allow duplicate elements?
* Does it accept null?
* Does it allow accessing elements by index?
* Does it offer fast adding and fast removing elements?

![Decision for using collections](https://www.logicbig.com/tutorials/core-java-tutorial/java-collections/java-collection-cheatsheet/images/choosing.png)

## 2. Always prefer using interface type when declaring a collection
It's better to declare a list like this:
```java
List<String> listNames = new ArrayList<String>();   // (1)
```
instead of:
```java
ArrayList<String> listNames = new ArrayList<String>();  // (2)
```
 
**What's the difference between (1) and (2)?**

In (1), the type of the variable `listNames` is `List`, and in (2) `listNames` has type of `ArrayList`. By declaring a collection using an interface type, the code would be more flexible as you can change the concrete implementation easily when needed, for example:
```java
List<String> listNames = new LinkedList<String>();
```
When your code is designed to depend on the `List` interface, then you can swap among `List`'s implementations with ease, without modifying the code that uses it.

## 3. Specify initial capacity of a collection if possible
Almost concrete collection classes have an overloaded constructor that specifies the initial capacity of the collection (the number of elements which the collection can hold when it is created). That means if you're pretty sure how many elements will be added to the collection, let specify the initial capacity when creating a new instance of that collection. For example:
```java
List<String> listNames = new ArrayList<String>(5000);
```
This creates an array list that can hold 5000 elements initially. If you don't specify this number, than the array list itself will have to grow its internal array each time the current capacity is exceeded, which is inefficient. Therefore, consult JavaDocs of each collection to know its default initial capacity so you can know whether you should explicitly specify the initial capacity or not.

## 4. Prefer `isEmpty()` over `size()`
Avoid checking the emptiness of a collection like this:
```java
if (listStudents.size() > 0) {
    // dos something if the list is not empty  
}
```
Instead, you should use the `isEmpty()` method:
```java
if (!listStudents.isEmpty()) {
    // dos something if the list is not empty
}
```
**There's no performance difference** between `isEmpty()` and `size()`. The reason is for the readability of the code.

## 5. Do not use the classic for loop
There’s nothing wrong if you write code to iterate a list collection like this:
```java
for (int i = 0; i < listStudents.size(); i++) {
    Student aStudent = listStudents.get(i); 
    // do something with aStudent
}
```
However, this is considered as bad practice because using the counter variable i may lead to potential bugs if it is altered somewhere inside the loop. Now, it's better to use the enhanced for loop like this:
```java
for (Student aStudent : listStudents) {
    // do something with aStudent
}
```

## 6. Using `Arrays` and `Collections` utility classes
Be aware that the Java Collections Framework provides two utility classes named `Arrays` and `Collections` which give us many useful functionalities. 

For example, the `Arrays.asList()` method returns a list collection containing the given elements, as you can see I used this method in many examples:
```java
List<String> listFruits = Arrays.asList("Apple", "Banana", "Orange");
List<Integer> listIntegers = Arrays.asList(4, 5, 6, 3, 2, 1);
List<Double> listDoubles = Arrays.asList(0.1, 1.2, 2.3, 3.4);
```
And the `Collections` class provides various useful methods for **searching**, **minimum and maximum**, **sorting**, **modifying elements**, **reversing**, **rotating**, **shuffling**, ... in a collection (almost on lists). 

:warning: Therefore, remember to look at these two utility classes for reusable methods, before looking for other libraries or writing your own code.
Read JavaDoc of Collections utility class for more details.
### Examples:
```java
System.out.println("Maximum int element : " + Collections.max(listIntegers));  // prints 6
Collections.rotate(listFruits,1);  // rotates the collection by distance +1 ["Orange", "Apple", "Banana"]
Collections.sort(listIntegers);  // sort elements in ascending order [1, 2, 3, 4, 5, 6]
Collections.sort(listIntegers, Collections.reverseOrder()); // sort in descending order
Collections.swap(lisDoubles, 0, 2);  // swap two elements in index 0 and 2 [2.3, 1.2, 0.1, 3.4]
```

## 7. When should I use `Set` instead of `List`?
Unlike List, Set doesn't keep insertion order and doesn't allow any duplicates as presented in the following example:
```java
ArrayList numbers = new ArrayList();
numbers.add("1");
numbers.add("2");
numbers.add("3");
numbers.add("2");
//Converting ArrayList into HashSet in Java
HashSet numberSet = new HashSet(numbers);  // the set contains ["1", "2", "3"]
numberSet.add("2"); // "2" is not added to the set because it exists
numberSet.contains("3")  // returns true
```
Popular implementation of `List` interface in Java includes `ArrayList`, `Vector` and `LinkedList`. While popular implementation of `Set` interface includes `HashSet`, `TreeSet` and `LinkedHashSet`.

:warning: If an ascending order is aimed while adding elements, prefer using directly the `TreeSet` implementation instead of `HashSet` and `Collections.sort()` (see the decision diagram on the top of this page).

## 8. What are `Map` useful for?
`Map` interface is useful to map keys to values. A map cannot contain duplicate keys; each key can map to at most one value. Thus, `Map` in Java allows duplicate value which is fine with `List` which also allows duplicates but `Map` doesn't allow duplicate key.
```java
HashMap<String, String> animals = new HashMap<String, String>();
animals.put("cat", "one");
animals.put("dog", "two");
animals.put("mouse", "one");

// converting HashMap keys into ArrayList
List<String> keyList = new ArrayList<String>(animals.keySet());
System.out.println("List of keys" + keyList);  // ["cat", "dog", "mouse"]

// converting HashMap Values into ArrayList
List<String> valueList = new ArrayList<String>(animals.values());
System.out.println("Size of Value list from Map: " + valueList.size());  // 3

// iterating a map
for (String key : animals.keySet()) {
   System.out.println("Key: " + key + " Value: " + animals.get(key));
}
```
Notice that `get()` method looks into the `HashSet` and, if found, returns the value for the key. 

We can use the `containsKey` to see if the key exists. It returns true if the key is found, and false otherwise.
```java
if (animals.containsKey("cat")) {
    System.out.println("cat was found");
}
```
Notice also that `put()` will replace an existing value. But `putIfAbsent()` will not. It only adds the value to the `HashMap` if no key currently exists for it.
```java
animals.putIfAbsent("mouse", "three");
```
## 9. How to sort a `Map`?
:warning: If the keys should be sorted, instead of using `HashMap`, **it is recommended to use `TreeMap` implementation** which ensures the insertion of keys in ascending order.

Otherwise, a `HashMap` is unordered. It cannot be directly sorted, but we can sort its keys and process them (and their values) in order. We use `keySet `and add the keys to an `ArrayList`.
```java
// put keys into an ArrayList and sort it
Set<String> set = animals.keySet();
ArrayList<String> list = new ArrayList<String>();
list.addAll(set);
Collections.sort(list);

// display sorted keys and their values
for (String key : list) {
    System.out.println(key + ": " + hash.get(key));
}
```

## 10. How to iterate over a `String` charachters easily?
If you want to iterate over the characters in a `String` of text so that you can manipulate them at the character level, use a combination of String helper methods to gain access to the String at a character level. In the following example, the `String` named `str` is broken down using the `toCharArray()` method:
```java
String str = "Break down into chars";
for (char chr:str.toCharArray()){
    System.out.println(chr);
}
```
The same strategy could be used with the traditional version of the for loop. An index could be created that would allow access to each character of the String using the `charAt()` method. This second example, using the traditional for loop, might perform faster.
```java
for (int x = 0; x <= str.length()-1; x++){
   System.out.println(str.charAt(x));
}
```
Note the first example using **`toCharArray()` generates a new character array**. This array can be sorted easily using `Arrays.sort()` utility class method.

## 11. What is the difference between `Collection` and `Collections`?
`Collection` is an interface whereas `Collections` is a class. `Collection` interface provides normal functionality of data structure to `List`, `Set` and `Queue`. But, `Collections` is a utility class used to sort and synchronize collection elements.
### References
* [http://www.codejava.net/java-core/collections/18-java-collections-and-generics-best-practices](http://www.codejava.net/java-core/collections/18-java-collections-and-generics-best-practices)
* [http://codingraptor.com/java/core-java/sample-program-problem-solving-with-java-sets/](http://codingraptor.com/java/core-java/sample-program-problem-solving-with-java-sets/)
* [https://en.proft.me/2013/11/3/java-collection-framework-cheat-sheet/](https://en.proft.me/2013/11/3/java-collection-framework-cheat-sheet/)