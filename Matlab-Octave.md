# Matlab/Octave

# Syntax

In the program you can do calculations. by Typing the below. Then press enter it will return ***ans = 15*** and in the workspace it will have the variable ans = 15.  This changes with the most recent command. 

        7+8
***Declaring variables***

You can declare the variables as below and use them as such. These will appear in the workspace section
     x = 10 
     y=8
     v = x+y 

***Arrays/matrices***

This will return **1 2 3 4 5 6 7  8 9 10**
      x=1:10
 
This makes the away downwards 

1

2

3

ect 
      x'

OR 

This will generate the amount of values between the starting and end values. ***;*** will add a new row to the array 

     x = linespace[<starting value>, <end value> <amount of values>]

       
 If you add to x then it will add the value to everything in the array.


           x+ 2

Getting a value in the matrices. 

In this example A will look like 


        A=[5 3 4 2 ; 8 9 0] ;
![image](https://user-images.githubusercontent.com/108498587/227025407-ad8a6f9c-d707-4aa7-8e71-d93a543a6930.png)

To access the variables we can use the following. it will return 8

       A(2,1)

or we can use 

     A(end)

 setting an array of 5 to 0. output: 0 0 0 0 0

            errors = zeros(1,5) 

***Random numbers***

This returns a random number between 1-10. second creates an array of 10 numbers
  

     A=randi(10)
     A = randi(10,1,10)
or 
    randomDataPoint = randperm(1, 5);

![image](https://user-images.githubusercontent.com/108498587/227033507-55cfb518-ec2b-4b42-9a1f-28a6dcf008ae.png)



***if statements:***

In this we are seeing if 3 is repeated 3 or more times in the random array

        if sum(A==3)>=3
          disp('test')
        end
   
![image](https://user-images.githubusercontent.com/108498587/227034109-5ebc1905-0039-45bb-950f-6faa6382bfe8.png)
    


***loops***

      for i= 1:10
          i
      end


         for i = 1:length(A)
          i
      end


***print statements***

          disp('The triangle is an equilateral triangle.');

or 
          fprintf('Correct\n');

# Data Structures


This clears the command window ( but keeps the workspace variables)

       clc

This clears the workspace varibales 

        clearvars

clears plots 

           close all

This shows us all the variables declared

      whos

Comments 
          %this is a comment

**If we dont have ; it will not create the variables but will not return them in our terminal window.**

This example will NOT output anything but will create the variables
  
       x =10;
       y=x + 7;
       w = x + y; 


This example will create the variables and output w
  
       x =10;
       y=x + 7;
       w = x + y;
       w

Anonymous function: 

This makes it so that if we have that we can either use x or y . if we input y(128) then it will output x. this will be a function handle. 
     
   x = linespace(0,5);
        y=@(x) ((-(x-3).^2) +10;

    y(128)
    
plotting a graph:
       
         x= linspace(-10,10);
         y1=(-(x-3).^2) +10;
         y2=(-(x-3).^2) +15;
         y3=(-(x-5).^2) +10;

        figure(1)
        plot(x,y1)
        xlabel('x')
        ylabel('y1')
        title('Y vs x - problem A')
        grid on

       hold on % this lets you have another graph
       plot(x,y2)
       hold on
       plot(x, y3)

      legend('Y1', 'Y2', 'Y3')

![image](https://user-images.githubusercontent.com/108498587/227032237-7dabf1e0-2f79-4254-b729-05085d96f08f.png)


***Pie graph***

figure; 
      pie([<percent>,isoscelesPercent, scalenePercent, rigthPercent], {'<nameOfThePercent>', 'Isosceles', 'Scalene', 'Right angle'});
      title('Triangle Types');
      legend('Location', 'bestoutside', 'Fontsize', 13.5);

***Reading csv files***
This will open the csv file and makes test all the values in the first column 

        data = csvread('<Name>.csv');
        test =data(:,1); 
 
getting a single value from test. This will give me the 3rd value in the test variable.
         
           X1 = test(3);
         
***sections***

Sections will run independently. you can run different things in the same script. run vs run section. 

        %% section Name


# Supported paradigms:
**How have the basic building blocks been abstracted?**

 Matlab does not force subclasses to implement methods with the same signature or attributes. 

**Does the language support object-oriented, functional, logical and/or procedural programming?**

It uses both procedural and object oriented techniques. It uses objects and ordinary functions together. 


**Does it pass by value or by pointer/reference?**

Matlab passes the by value. 

**Does the language support polymorphism or inheritance or some similar concepts, what about multiple inheritance?**

It supports both inheritance from a super class and interfaces defined by abstract methods. It not only supports one inheritance but multiple. It also supports polymorphism which is generally used for math problems. 


# Under the hood
**Do you use the language to script or program?**

It is a scripting language, but has has some functions. 

**How is it interpreted, compiled, built into executables etc**

It uses an interpreter. 

**How does the language manage memory?**

It stores the number or charector it allocates a continous block of memory and stores it in that memory block. A lot of the code is in arrays. It also stores information about the array data such as class dimensions in a different block of memory called header. 


**How good is the language at interfacing with other languages, or programs written in other languages, or hardware?**

It is fairly good at it depending on the language. You can convert matlab into C C++ very easily. You can also call functions and object from another language. 

# Links

basics of matlab
https://www.youtube.com/watch?v=7f50sQYjNRA 

importing a csv
https://www.youtube.com/watch?v=EcTxVePiobA

fitted curves
https://www.youtube.com/watch?v=0pqSL3ezwVo

https://www.mathworks.com/help/matlab/ref/feval.html  
