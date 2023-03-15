# Racket

# Syntax

**Functions**

This is how to create a function. Need another ***)*** to close the function

     (define (<nameOfFunction> <input> )

calling the function
     
    (<functionName> <input>)

**Basic Syntax**

printing 

        (print <whatToPrint>)

**if statements**

    ( cond
     [(= num 3) (print "something")]
      [else
       (print newShape2)]))


or but this has to be an if and else statement ( not used a lot)

    (if(< x y)....<first condition> <second condition>)

**Recursion**

create a function:
    
     (define (<functionName> <input>) )
 
     <conditonStatement>
   
     (<fucntionName> <input +changeToStopRecursion>)

***math***
 
you need to put the calculations at the beginning . 

     (+ x y) 

     (=(remainder x y)0))
  
This will print the numbers between 10-20
    
      (range 10  20)


***equal***

This compares the first word and the second word if it is the same then it will do the function or return true.

      ((eq? <'first word>'<second Word>) <function or return>)

# Data Structures

*slideShow*

this draws pictures to the screen. very simple to use. 

This draws a rectangle onto the screen
     
      (filled-rectangle 25 25)

       (colorize shape2 "red")

**Cons**

This is function that accepts two values when the second argument is not empty. This joins he the cons and are printed. The example bellow would print (' 1 2 3 ). This is more often than not adding a list together.

     (cons 1 (list 2 3)

***Lists***

This is a way to store values similar to an array in other languages.  This example prints b. "first list" will print out the first element in that list. rest will skip the first element and print out the rest. There are more in the link below.

        (list-ref ( list 'a 'b 'c) 1)

        (first list)

        (rest list)

apply this takes in a list and then does the math function associated with it. This would output 10. The second one would output 4. There are other functions as well min, max + - * / etc. 

       (apply + '(1 2 3 4))
       
        (apply max '(1 2 3 4))

*** empty***

This is to check if the list is empty and if so returns something

       (cond
        
        [(empty? <list>) <return what you want>]

***Files***
with-input-from-file allows us to use a block of code with the file as an input source. Needs two arguments String (file path) and a function. 

       (with-input-from-file "<path/file.txt>"
       
        (lambda ()

        (<function>(current-input-port))))

reading an input from files is 

(define <variableForInput>(read input))

***maps***

This goes with lists. In this example its going through the test list and adding one so it will end with ** 2 3 4 5**
 If you have a function that takes in a list and call it with maps it will apply that function to everything in the list. 

       (define test (list 1 2 3 4 ))
       
       (define(addOne test)
        
        (map (lambda (x) add1 x)) test))

or can call it from the parameters instead of having it in the function

(map addOne test))



# LINKS

***https://docs.racket-lang.org/reference/if.html*** 

***https://docs.racket-lang.org/reference/generic-numbers.html***

***https://docs.racket-lang.org/guide/Pairs__Lists__and_Racket_Syntax.html***

***https://docs.racket-lang.org/reference/pairs.html***

***https://docs.racket-lang.org/reference/file-ports.html***

***https://docs.racket-lang.org/rosette-guide/sec_equality.html***

cons/lists video 

***https://www.youtube.com/watch?v=Qy3_zTbQRmE&t=183s***

maps video

***https://www.youtube.com/watch?v=J5iH3mr6CLU***

