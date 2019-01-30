Welcome to the food-detector wiki!
This is from my 2016 or earlier extract found on the [Ardunio Project Hub](https://create.arduino.cc/projecthub/crispylel/food-detector-6178cc) website.

# Concept
Different fruits (let's take that as food for now) may have different resistances, which might depend on the sugar content, water levels, nutrients etc. This makes it easier to identify the food using basic voltage-divider circuit and a bit of a code. So we gonna make a simple probe by using two metal rods separated by an insulator and connect it to a voltage-divider circuit. The Arduino analog input is going to be used to find the analog value (resistance in most cases) we are getting out of the circuit.

# Setup
## Ingredients
Here is the list of items required for this project:
* Arduino (Any Flavor)
* LCD (Optional) - get a i2C version, makes life easier.
* 10KOhm resistor
* Two rods with insulator, check picture in circuit setup
* Breadboard
* Apple and your fruit to your liking

## Circuit Setup
![](https://hackster.imgix.net/uploads/image/file/163768/FFXJ85NI7XR727P.LARGE.jpg)

## Code Concept
So here is the breakdown for you, tho you get the code from the Code tab:
* Check resistance range of different foods using Serial Output.
* Use those resistances to make create a range.
* Serial Output the food name

**Note: Set and experiment your own resistances, my apple != your apple**

# Go Further
This project was inspired from this website [Sures Kumar](http://sureskumar.com/?p=589). All credits to him for sparking my curiosity. You can setup Processing and display food images rather than just displaying on LCD. Goto the website and see what Sures Kumar did and build your own interactive food platform.