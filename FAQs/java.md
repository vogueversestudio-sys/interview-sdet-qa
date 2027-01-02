# Java — Interview Q&A

## 1. General Java questions: abstract class, interface, reverse a string, arrays, exceptions, throw and throws.

**Spoken answer**

An abstract class can have both normal methods and abstract methods, and it can have variables and a constructor. A class can extend only one abstract class. An interface is a contract: it says what to do, not how, and a class can implement many interfaces. I use an abstract class when classes share common code, like a BasePage with common click and wait methods. I use an interface when I only want a common rule, like WebDriver, which Chrome and Firefox drivers both implement.

**Reference / short answer**

Abstract class: partial implementation, state and constructors, single inheritance - use it for an is-a base with shared code (BasePage, BaseTest). Interface: a contract with multiple inheritance of type and default/static methods since Java 8 - use it for capabilities (WebDriver, ITestListener).

---

## 2. How is inheritance implemented in your automation framework?

**Spoken answer**

I use all four OOP concepts in my framework. Inheritance: every test class extends BaseTest, so browser setup and teardown are written once. Encapsulation: locators in page classes are private and the test uses public methods like login. Polymorphism: I write WebDriver driver equals new ChromeDriver, so the same code works for any browser, and I have overloaded methods like click with different parameters. Abstraction: tests call simple methods and do not know the Selenium details inside.

**Reference / short answer**

Encapsulation: private locators behind public page methods. Inheritance: BaseTest/BasePage. Polymorphism: WebDriver driver = new ChromeDriver(), overloaded utilities, overridden listener methods. Abstraction: interfaces or abstract bases that hide driver and wait details.

---

## 3. Write a program to find duplicate elements in a String array.

**Spoken answer**

I explain the approach first and then write the code. I use a HashSet. I loop through the array and try to add each item to the set. The add method returns false if the item is already there, so that item is a duplicate and I print it. This takes one loop, so the time is O of n, with O of n extra space. If the interviewer does not want a collection, I can use two loops or sort the array first and compare neighbours.

**Reference / short answer**

Add each element to a HashSet; add() returning false identifies a duplicate. See Coding sheets.

---

## 4. Count the occurrences of the elements of a list using a HashMap.

**Spoken answer**

I use a HashMap where the key is the character or item and the value is the count. I loop once. If the key is not in the map I put it with count one; if it is there, I increase the count by one. In Java I can do this in one line with map.merge. At the end I print the map. If the order should be the same as the input, I use a LinkedHashMap. Time is O of n.

**Reference / short answer**

map.merge(item, 1, Integer::sum) for each element. See char_frequency in the Coding sheets.

---

## 5. Count the duplicates in a given String without using loops or collections.

**Spoken answer**

The normal way is a HashMap: count every character and print the ones with count more than one. If the interviewer says no loops and no collections, I use indexOf and lastIndexOf. If the first position and last position of a character are different, it appears more than once. With Java streams I filter on that condition and call distinct. I also ask if upper and lower case should be treated the same, and if spaces should be ignored.

**Reference / short answer**

With streams: s.chars().filter(c -> s.indexOf(c) != s.lastIndexOf(c)).distinct().count(); or recursion comparing length before and after replace().

---

## 6. Explain method overriding in Java.

**Spoken answer**

Overloading means the same method name with different parameters in the same class. Java decides which one to call at compile time. Overriding means a child class writes its own version of a parent method with the same name and parameters, and Java decides at run time. An example from automation: I have click with a By locator and click with a WebElement, which is overloading. In my TestNG listener I override onTestFailure to take a screenshot, which is overriding.

**Reference / short answer**

Overloading: same name, different parameter lists, resolved at compile time. Overriding: a subclass redefines an inherited method with the same signature, resolved at runtime. Framework examples: click(By) and click(WebElement); overriding onTestFailure in a listener.

---

## 7. Reverse the word order of 'My name is ABC'.

**Spoken answer**

I split the sentence on spaces, which gives me an array of words. Then I loop from the last word to the first and add each word to a StringBuilder with a space between. For 'My name is ABC' the result is 'ABC is name My'. I trim the input first and split on one or more spaces, so extra spaces do not create empty words. Time is O of n.

**Reference / short answer**

Solved in the Coding_Java, Coding_Python and Coding_JavaScript sheets.

---

## 8. Find the second minimum and second maximum of an array without sorting.

**Spoken answer**

I do it in one loop without sorting. I keep two variables, largest and second largest. For each number: if it is bigger than largest, the old largest becomes second and this number becomes largest. Otherwise, if it is bigger than second and not equal to largest, it becomes second. The same idea works for the second smallest. I also mention edge cases: fewer than two numbers, or all numbers the same, where there is no second value.

**Reference / short answer**

Track min/second-min and max/second-max in one pass. See second_largest in the Coding sheets.

---

## 9. What is the difference between ArrayList and LinkedList?

**Spoken answer**

ArrayList stores data in a dynamic array, so reading by index is very fast, but adding or removing in the middle is slow because elements must shift. LinkedList stores data as nodes linked to each other, so adding and removing is fast, but reading by index is slow because it walks through the nodes. In automation I mostly use ArrayList, for example to store a list of web elements or texts, because I read more than I insert.

**Reference / short answer**

ArrayList is a dynamic array: O(1) index access, O(n) insert/delete in the middle. LinkedList is a doubly linked list: O(1) insert/delete at the ends or at a known node, O(n) access and more memory per element.

---

## 10. Why use an ArrayList instead of an array?

**Spoken answer**

An array has a fixed size, so I must know the size at the start. An ArrayList grows and shrinks by itself, and it has ready methods like add, remove and contains. So when I do not know how many elements I will get, like links on a page, I use ArrayList. To choose a collection: List when I need order and duplicates, Set when I need unique values, and Map when I need key and value pairs. TreeSet or TreeMap if I need sorting.

**Reference / short answer**

ArrayList resizes dynamically and offers the Collections API (add, remove, contains, streams, generics); arrays are fixed size but can hold primitives and are slightly faster.

---

## 11. Write the code for a database connection.

**Spoken answer**

I use JDBC. First I get a connection with DriverManager.getConnection, giving the database URL, user and password. Then I create a PreparedStatement with my query and run it. For a select I get a ResultSet and loop through it with next to read the values. At the end I close everything, or I use try-with-resources so it closes by itself. I keep this in a database utility class and use it to check that UI or API actions saved the right data.

**Reference / short answer**

JDBC: Connection con = DriverManager.getConnection(url, user, pwd); try (PreparedStatement ps = con.prepareStatement(sql); ResultSet rs = ps.executeQuery()) { while (rs.next()) ... }. Wrap it in a DB utility to assert data after UI/API actions.

---

## 12. Write programs to find a factorial and to reverse a number.

**Spoken answer**

Factorial of n is n multiplied by every number below it down to one. With recursion, the method returns one when n is zero or one, and otherwise returns n times factorial of n minus one. With a loop, I start with result one and multiply from two to n. I mention that the result becomes very big quickly, so I use long, and BigInteger for large numbers. To reverse a number, I take the last digit with modulo ten and build the new number in a loop.

**Reference / short answer**

Solved in the Coding_Java, Coding_Python and Coding_JavaScript sheets.

---

## 13. What is a LinkedHashMap and where is it used?

**Spoken answer**

HashMap stores key and value pairs. It uses the key's hash code to decide where to store the entry, so get and put are very fast. Keys are unique, it allows one null key, and it does not keep any order. LinkedHashMap is the same but keeps the order in which I inserted. TreeMap keeps keys sorted. In my framework I use a map for test data, where the column name is the key and the cell value is the value.

**Reference / short answer**

A HashMap that also keeps a linked list of entries, so iteration follows insertion order (or access order when constructed with accessOrder = true, which makes it an LRU cache). Use it when order matters, e.g. ordered headers or character counts.

---

## 14. Implement a program to check whether a string is a palindrome.

**Spoken answer**

A palindrome reads the same from both sides, like 'madam'. I use two pointers, one at the start and one at the end. I compare the two characters. If they are different, it is not a palindrome. If they are the same, I move both pointers towards the middle and repeat. If the pointers meet, it is a palindrome. I convert to lower case first so 'Madam' also passes. Time is O of n and I do not need extra space.

**Reference / short answer**

Solved in the Coding_Java, Coding_Python and Coding_JavaScript sheets.

---

## 15. Write the code for, and explain, the Singleton design pattern.

**Spoken answer**

Singleton means only one object of a class exists in the whole program. I make the constructor private so nobody can create an object from outside. Then I give a public static method, getInstance, which creates the object the first time and returns the same object every time after that. In a framework I use it for the config reader or the report manager. For the driver I do not use a plain singleton in parallel runs; I use ThreadLocal so each thread gets its own driver.

**Reference / short answer**

Private constructor plus a static accessor that returns the only instance (enum or holder idiom for thread safety). Used for config readers and report managers; for WebDriver prefer ThreadLocal instances so parallel tests do not share a browser.

---
