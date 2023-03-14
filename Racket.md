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


or 

    (if(< x y).... )

**Recursion**

create a function:
    
     (define (<functionName> <input>) )
 
     <conditonStatement>
   
     (<fucntionName> <input +changeToStopRecursion>)

# math
 
you need to put the calculations at the beginning . 

     (+ x y) 

     (=(remainder x y)0))
  
This will print the numbers between 10-20
    
      (range 10  20)



# Data Structures

*slideShow*

this draws pictures to the screen. very simple to use. 

This draws a rectangle onto the screen
     
      (filled-rectangle 25 25)

       (colorize shape2 "red")

**Cons**

This is function that accepts two values when the second argument is not empty. This joins he the cons and are printed with a dot. The example bellow would print '("banana" . "split"). This is more often than not adding a list together.

     (cons "banana" "split")


***Lists***

This is a way to store values similar to an array in other languages.  This example prints b. "first list" will print out the first element in that list. rest will skip the first element and print out the rest. There are more in the link below.

        (list-ref ( list 'a 'b 'c) 1)

        (first list)

        (rest list)

# LINKS

***https://docs.racket-lang.org/reference/if.html*** 

***https://docs.racket-lang.org/reference/generic-numbers.html***

***https://docs.racket-lang.org/guide/Pairs__Lists__and_Racket_Syntax.html***

***https://docs.racket-lang.org/reference/pairs.html***

***https://docs.racket-lang.org/reference/file-ports.html***

cons/lists video 

***https://www.youtube.com/watch?v=Qy3_zTbQRmE&t=183s***