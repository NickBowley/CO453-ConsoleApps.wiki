# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## App Functions 
### Basic Features (45%)
The application does:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output accepts numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application does:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance into the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Class Diagram
![UML Diagram App01](https://user-images.githubusercontent.com/116365231/222685383-d44b02b8-db35-4394-98ce-54a5ac38ec1d.png)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data


![Distance Converter Screenshot 1](https://user-images.githubusercontent.com/116365231/222744886-a6ff9684-a386-4a01-8034-b3a22a88883c.png)


### Screen Shot 2 
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Distance Converter Screenshot 2](https://user-images.githubusercontent.com/116365231/222745341-51e077ee-b909-48ca-a11b-8117fb1059c6.png)

## Feature Testing
### Unit Testing (50% of Testing)

![Distance Converter Unit Test](https://user-images.githubusercontent.com/116365231/222745717-52bd95c2-dfb6-4202-9532-4abddb3584fc.png)


## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation