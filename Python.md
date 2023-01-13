# Python
## Syntax
**Variables:** don't need to declare the type

> **ex:** *character_name = "Mike"*

**print statements:** *print("whatever it is")*

**Strings:** 

**there are more functions these are just the most common**

>example: *stringName = "testing"*

>*len(stringName)* : this is the length of the string ***(7)***

>*stringName[0]* : this gives you the first character of the string ***(t)***

>*stringName.index("e")* : this gives us the first index of that character ***(1)*** , you can also put in words and it will return where the beginning of it starts.

>*stringName.replace("testing", "hello")* : this replaces the first word inputted with the second word.

my_num =5
>*str(my_num)* : this makes a number a string function

**imports**
>*from math import* : this gives us a bunch of math functions

**inputs from user**
>name =*input("whatever: ")* : this will print whatever and prompt user to enter something

**Lists**

**there are more functions these are just the most common**

> *friends = ["mike", "karen", "Jim"]* : stores multiple values kind of like arrays

> *friend = ["mike", 22, false]* : does not have to be the same type

> *friends[2]* : access the value at that index ***Jim***

> *friends.append("Creed")* : this lets you add onto the lists at the end

> *friends.insert(1,"kelly")* : this lets you add the name into that index all other values will be pushed ***mike **kelly** karen Jim***

**functions**

>***any code inside the function must be indented if its not then it is not part of the function***

>*def sayhi(name)*

>>*print("Hello User " + name)*

**Calling function**

>*sayhi("ashley")*

**if statements**

>*is_male = true*

>*if is_male:*

>> *print("whatever")*

this would print the *whatever* but if *is_male = false* it would not print anything also make sure to indent

> *elif* , *or* , *and*,  *not*, *==* , *<=*

these are all different things to do with if statements

**Dictionary**

>*monthConversions = {*

>> *"Jan" : "January",*

>> *"Feb" : "February"*

> *}*

>*monthConversions.get("Feb"): this will give you the full name ***February***

>*monthConversions.get("whatever", "not a valid key"): this will give you the full name if it is in function, if it is not it will print out ***not a valid key***

**loops:** 

> *for letter in "Giraffe Academy":

>> *print(letter)*

this prints out the letter in the string. so it would print out ***G*** ***i*** until there are no more letters

> *for index in range(10):

>> *print(index)*

index is essentially i in java. this would print ***0-9***

**Comments**
> Comments are *#whatever I want* *''' multiple line comments '''* 

**Classes and objects**

>**make a new file for they objects**

> *class Student:*

>>*def __init__(self, name, major, gpa, is_on_probation ):*

>>>*self.name = name*
>>>*self.major = major*
>>>*self.gpa= gpa*
>>>*self.is_on_probation = is_on_probation *


**in another class**
from ***fileName*** import ***className***
>*from Student import Student*

>*student1 = Student("jim" , " buissness" , 3.5, false)*

>*student1.gpa* : this will get you the gpa ***3.5*** 

>def on_honor_roll(self):

>> if self.gpa >=>3.5:

>>> return true

>>else: 

>>> return False

***you can have functions inside the classes***



