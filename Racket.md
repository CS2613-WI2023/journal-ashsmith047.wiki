# Racket

# Syntax

**Functions**

This is how to create a function. Need another ***)*** to close the function

     (define (<nameOfFunction> <input> )

Calling the function
     
    (<functionName> <input>)

**Basic Syntax**

Printing 

        (print <whatToPrint>)

**If Statements**

    ( cond
     [(= num 3) (print "something")]
      [else
       (print newShape2)]))


or but this has to be an if and else statement ( not used a lot)

    (if(< x y)....<first condition> <second condition>)

**Recursion**

Create a function:
    
     (define (<functionName> <input>) )
 
     <conditonStatement>
   
     (<fucntionName> <input +changeToStopRecursion>)

**Math**
 
You need to put the calculations at the beginning . 

     (+ x y) 

     (=(remainder x y)0))
  
This will print the numbers between 10-20
    
      (range 10  20)


**equal**

This compares the first word and the second word if it is the same then it will do the function or return true.

      ((eq? <'first word>'<second Word>) <function or return>)

# Data Structures

**SlideShow**

This draws pictures to the screen. very simple to use. 

This draws a rectangle onto the screen
     
      (filled-rectangle 25 25)

       (colorize shape2 "red")

**Cons**

This is function that accepts two values when the second argument is not empty. This joins he the cons and are printed. The example bellow would print (' 1 2 3 ). This is more often than not adding a list together.

     (cons 1 (list 2 3)

**Lists**

This is a way to store values similar to an array in other languages.  This example prints b. "first list" will print out the first element in that list. rest will skip the first element and print out the rest. There are more in the link below.

        (list-ref ( list 'a 'b 'c) 1)

        (first list)

        (rest list)

**Apply**

This takes in a list and then does the math function associated with it. This would output 10. The second one would output 4. There are other functions as well min, max + - * / etc. 

       (apply + '(1 2 3 4))
       
        (apply max '(1 2 3 4))

**Empty**

This is to check if the list is empty and if so returns something

       (cond
        
        [(empty? <list>) <return what you want>]

**Files**

With-input-from-file: allows us to use a block of code with the file as an input source. Needs two arguments String (file path) and a function. 

       (with-input-from-file "<path/file.txt>"
       
        (lambda ()

        (<function>(current-input-port))))

Reading an input from files is 

(define <variableForInput>(read input))

**Maps**

This goes with lists. In this example its going through the test list and adding one so it will end with ** 2 3 4 5**
 If you have a function that takes in a list and call it with maps it will apply that function to everything in the list. 

       (define test (list 1 2 3 4 ))
       
       (define(addOne test)
        
        (map (lambda (x) add1 x)) test))

or can call it from the parameters instead of having it in the function

(map addOne test))

# Supported Paradigms

**How have the basic building blocks been abstracted?**

Racket has a foreign interface that allows parenthesized c level programming. Programmers can use the c library to import functions and data structures to be used with racket values. 

**Does racket support object-oriented, functional, logical and/or procedural programming?**

Yes, racket supports all of those. It also supports multi paradigm programming language so it can provide suppose for more programming styles. 

Object-oriented: Racket is class based oriented.

Functional: It has functional programming. There is support for higher functions closures etc. 

Logical: Racket has three logic programming languages Racklog, a Prolog-like language; a Datalog implementation and a miniKanren.

Procedural programing: It supports procedural programming for loops

**Can you be declarative, or imperative?**

Racket is imperative. Its very much step by step for the code. 

**Can you use dynamic typing or just static typing, does it even have types?**

It uses Dynamic typing. This means that errors are not detected until the code is actually run. 

**Does the language support polymorphism or inheritance or some similar concepts, what about multiple inheritance?**

It uses parametric polymorphism. It allows abstraction to types and values.

 
# Under the Hood

**Do you use the language to script or program?**

Racket is a programming language , but there is a way to turn racket files into an executable scripts. 

**How is it interpreted, compiled, built into executables etc.** 

Racket uses a compiler called racket that is the core compiler, interpreter and run time system. It compiles in two stages. The first being bytecode form. Then it changes to machine code. 

**How does the language manage memory?**

Racket uses the garbage collector like in C. You can use both malloc and allocation function. 

**Do you have direct access to memory through the language?** 
  
Yes it has direct memory features ( pointers memory allocation) 

**How good is the language at interfacing with other languages,or programs written in other languages, or hardware?** 

Racket is really good with other language interface. It is designed to work with other languages specifiaclly C and java but there are others.  It can pass foreign libraries and data between the 2 languages. 

# LINKS

***https://docs.racket-lang.org/reference/if.html*** 

***https://docs.racket-lang.org/reference/generic-numbers.html***

***https://docs.racket-lang.org/guide/Pairs__Lists__and_Racket_Syntax.html***

***https://docs.racket-lang.org/reference/pairs.html***

***https://docs.racket-lang.org/reference/file-ports.html***

***https://docs.racket-lang.org/rosette-guide/sec_equality.html***

**cons/lists video**

***https://www.youtube.com/watch?v=Qy3_zTbQRmE&t=183s***

**Maps video**

***https://www.youtube.com/watch?v=J5iH3mr6CLU***


**basics power point ( download)**

***https://home.adelphi.edu/~pe16132/csc270/ppt/racket/RacketIntro.ppt*** 