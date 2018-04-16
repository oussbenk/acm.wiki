## 1. Which collection should I use for solving a problem?
To know which kind of collection (`List`, `Set`, `Map`, `Queue`, etc) is appropriate to solve the problem, you should figure out the characteristics and behaviors of each and the differences among them. You also need to know the pros and cons of each concrete implementation (`ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, etc).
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
This creates an array list that can hold 5000 elements initially. If you don't specify this number, than the array list itself will have to grow its internal array each time the current capacity is exceeded, which is inefficient. Therefore, consult Javadocs of each collection to know its default initial capacity so you can know whether you should explicitly specify the initial capacity or not.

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
There's no performance difference between `isEmpty()` and `size()`. The reason is for the readability of the code.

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
Be aware that the Java Collections Framework provides two utility classes named `Arrays` and `Collections` which give us many useful functionalities. For example, the `Arrays.asList()` method returns a list collection containing the given elements, as you can see I used this method in many examples:
```java
List<String> listFruits = Arrays.asList("Apple", "Banana", "Orange");
List<Integer> listIntegers = Arrays.asList(4, 5, 6, 3, 2, 1);
List<Double> listDoubles = Arrays.asList(0.1, 1.2, 2.3, 3.4);
```
And the `Collections` class provides various useful methods for **searching**, **minimum and maximum**, **sorting**, **modifying elements**, **reversing**, **rotating**, **shuffling**, ... in a collection (almost on lists). Therefore, remember to look at these two utility classes for reusable methods, before looking for other libraries or writing your own code.
Read JavaDoc of Collections utility class for more details.
### Examples:
```java
System.out.println("Maximum int element : " + Collections.max(listIntegers));  // prints 6
Collections.rotate(listFruits,1);  // rotates the collection by distance +1 ["Orange", "Apple", "Banana"]
Collections.sort(listIntegers);  // sort elements in ascendendant order [1, 2, 3, 4, 5, 6]
Collections.swap(lisDoubles, 0, 2);  // swap two elements in index 0 and 2 [2.3, 1.2, 0.1, 3.4]
```

### References
* [http://www.codejava.net/java-core/collections/18-java-collections-and-generics-best-practices](http://www.codejava.net/java-core/collections/18-java-collections-and-generics-best-practices)
* [http://codingraptor.com/java/core-java/sample-program-problem-solving-with-java-sets/](http://codingraptor.com/java/core-java/sample-program-problem-solving-with-java-sets/)