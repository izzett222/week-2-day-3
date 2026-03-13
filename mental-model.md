# Constants
## Question 1
A robot records the **first temperature of the day**, and that value must never change.
```java
int temperature = 20;  
final int firstTemperature;  
  
firstTemperature = temperature;  
temperature = 25;  
  
System.out.println(firstTemperature);
```

1. What will the program print?
2. Why is it allowed to assign to `firstTemperature` even though it is `final`?
3. What would happen if we tried this?

# Question 2
A treasure chest stores a **secret number**, but the number depends on a condition.
```java
final int number;  
  
int key = 5;  
  
if (key > 0) {  
    number = 10;  
}  
  
System.out.println(number);
```
1. Will this compile? Why or Why not?

# Question 3
A warehouse stores a **box of apples**.
```java
final int[] box = {1, 2, 3};  
  
box[0] = 10;
```
1. Will this compile?
2. Does `final` make the array immutable?
3. What exactly is `final` protecting?

## Question 4
```java
final int score;  
int level = 3; 
 
if (level > 0) {  
    score = 100;  
} else {  
    score = 50;  
}

System.out.println(score);

```

- Does this compile? Why or why not?

# Arrays
## Questions 1
- Why Is Array Length Fixed?
- How are array elements stored in the heap?
- Why isn't the length property a method?

## Question 2
- What default values do elements of arrays receive when the array stores primitive types such as `int` or `boolean`?
# Question 3
```java
int[] arr = new int[5];  
  
System.out.println(arr.length);
```

- Why does `length` exist even though we never stored it anywhere?
- Where is the length stored?


