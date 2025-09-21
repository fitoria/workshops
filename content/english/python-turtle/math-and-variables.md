---
title: "Simple Mathematical Operations and Variables"
date: 2025-09-21T13:24:17-07:00
weight: 7 
draft: false
---

## Mathematical Operations

Python can act as a calculator to perform basic mathematical operations: addition, subtraction, multiplication, and division. 

Addition, just like in school, is done with the **+** operator, for example:


``` python
10 + 10
```

Subtraction, just like in school, uses the minus sign: **-**


``` python
20 - 10
```

For multiplication and division, we use something slightly different than in school: for multiplication we use the asterisk sign: **\*** 

``` python
5 * 6 
```

And for division we use the slash: **/**

``` python
40 / 5
```

## Variables

Something that helps make our code more readable are variables. Variables are words we define that act as containers which can hold a value to be reused later in our code.

We can, for example, store the results of our mathematical operations in them.

Python makes it very easy to create variables: simply think of a name that is not a reserved keyword in the language (like if, def, int, str) and that is meaningful so it’s easy to understand when we read it.

``` python
# our age 
age = 12
# would store approximately how many days we have lived
days_lived = age * 365
```

For example, if we want to make a more readable function to draw a shape, we could write it like this:

``` python
def draw_shape(sides):
  # store the value of the 
  # operation 360 divided by the number of sides
  # to calculate the angle according to the shape
  angle = 360/sides
  turtle.forward(50)
  # we can use the calculated angle in the function
  turtle.left(angle)

# call the function for a triangle:
draw_shape(3)

# for a hexagon:
draw_shape(6)
```

{{% notice info %}}
## Reserved Words.

This is the list of reserved words in Python:

<div style="display: flex; flex-wrap: wrap; gap: 16px;">
  <div style="flex: 1 1 30%;">
    - False<br>
    - class<br>
    - from<br>
    - or<br>
    - None<br>
    - continue<br>
    - global<br>
    - pass<br>
    - True<br>
    - def<br>
    - break<br>
    - for<br>
  </div>
  <div style="flex: 1 1 30%;">
    - if<br>
    - raise<br>
    - and<br>
    - del<br>
    - import<br>
    - return<br>
    - as<br>
    - elif<br>
    - in<br>
    - try<br>
    - assert<br>
    - not<br>
  </div>
  <div style="flex: 1 1 30%;">
    - else<br>
    - is<br>
    - while<br>
    - async<br>
    - except<br>
    - lambda<br>
    - with<br>
    - await<br>
    - finally<br>
    - nonlocal<br>
    - yield<br>
  </div>
</div>

{{% /notice %}}
