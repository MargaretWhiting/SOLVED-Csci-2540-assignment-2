Download Link: https://assignmentchef.com/product/SOLVED-Csci-2540-assignment-2

<p>For this assignment, you will be writing a class called Point and another class called<br/>
ExtendedCircle. In addition, you need to write a class called ExtendedCircleTest class to test<br/>
the Point class and the ExtendedCircle class.<br/>
You need to include all three class in the same package. Name your package as<br/>
assg2_yourPirateId.<br/>
You are also required to use Javadoc comments at the beginning of your program, before each<br/>
method, and for each constant.<br/>
(1) The Point class<br/>
The Point class represents a point in the format of (x, y).<br/>
The Point class should include the following variables and methods:<br/>
• It should include x and y coordinates as instance variables. Use int type for both<br/>
variables.<br/>
• It should include two constructors, the default constructor and the two-parameter<br/>
constructor. The default constructor will set both x and y coordinates to 0. The twoparameter constructor will include a given x and y coordinates as parameters.<br/>
• It should include get/set methods for both x and y coordinates.<br/>
• It should include toString method which returns a string in the format of “(x, y)”.<br/>
• It should include distance method to calculate the distance between this point and<br/>
another point. In other words, it will take one parameter of Point type and returns a<br/>
double value. (You may use Math.sqrt method to calculate the square root).<br/>
• It should include the equals method with one parameter of Object type. It returns<br/>
boolean value. Two points are equal if they have the same x and y coordinates.<br/>
(2) The ExtendedCircle class<br/>
The ExtendedCircle class represents a circle with a center point and a radius.<br/>
The ExtendedCircle class should include the following variables and methods:<br/>
2<br/>
• It should include two instance variables, the radius and the center point. Use double<br/>
for radius and Point type for the center of the circle.<br/>
• It should include three constructors, the default constructor, the one-parameter<br/>
constructor, and the two-parameter one.<br/>
o The default constructor will set the radius to 1 and set the center to (0, 0).<br/>
o The one-parameter constructor will have a parameter of double type. The<br/>
parameter is the given radius. The center will be set to (0, 0).<br/>
o The two-parameter constructor will have two parameters, one with double type<br/>
and another one with Point type, which represent a given radius and a given<br/>
center point.<br/>
• It should include get/set methods for both the radius and center variables.<br/>
• It should include compArea method that computes the area of this circle. This method<br/>
does not have any parameter. It returns a double value. The formula to compute the<br/>
area of a circle with radius of r is PI*r2<br/>
.<br/>
• It should include compCircumference method that computes the circumference of this<br/>
circle. This method does not have any parameter. It returns a double value. The<br/>
formula to compute the circumference of a circle with radius of r is 2*PI*r.<br/>
• It should include the toString method which returns a string in the following format:<br/>
Radius: the value of the radius<br/>
Center: (x, y)<br/>
• It should include a method called positionToCircle. This method has one parameter of<br/>
Point type. It returns an int value. It determines whether a given point is inside the<br/>
circle (which returns -1), on the circle (which returns 0), or outside the circle (which<br/>
returns 1. You can use the distance between the point and the center of the circle to<br/>
determine.<br/>
• It should include a method called shift. This method has two parameters of int type. It<br/>
returns a new ExtendedCircle object with the center shifted by certain value on x and<br/>
y axis while the radius is the same. For example, if the parameters are 3 and 4, it<br/>
means that the center is shifted by 3 on x-axis and 4 by y-axis. If the parameters are<br/>
-3 and -4, it means that the center is shifted by -3 and -4 on x and y axis. The original<br/>
circle should not be changed.<br/>
• It should include a method called scale. This method has one parameter of double<br/>
type. It returns a new ExtendedCircle object with the radius scaled by a factor. For<br/>
example, if the parameter is 2.0, it means the radius of the new circle is double of the<br/>
original radius. If the parameter is 0.5, it means that radius of the new circle is half of<br/>
the original radius. The original circle should not be changed.<br/>
• It should include a method called overlap. This method has one parameter of<br/>
ExtendedCircle type and returns a boolean value. It tests whether this circle overlaps<br/>
with a given circle. If the distance between the center point of the two circles is less<br/>
3<br/>
than the sum of the radius, it means the two circles overlap. Otherwise, they do not<br/>
overlap.<br/>
• It should include the equals method. The parameter should be Object type and<br/>
returns boolean value. Two circles are equal if they have the same radius and the<br/>
same center point.<br/>
(3) The ExtendedCircleTest class<br/>
The ExtendedCircleTest class is to test the other two classes. It should include the main<br/>
method. You need to create multiple objects of Point class and ExtendedCircle class. You<br/>
need to test ALL the constructors and ALL the methods in both classes. You also need to test<br/>
all the cases. For example, for the equals method, you need to have at least two test cases,<br/>
one returns true and the other returns false. Similarly, for the positionToCircle method, you<br/>
need to test at least three cases (inside the circle, on the circle, and outside the circle).<br/>
Do not ask user to enter anything from the keyboard for this program.<br/>
Print sufficient and proper messages to show what you are testing and what the result is.<br/>
Technical Notes<br/>
• At the top of EVERY Java file you create, you must include a comment which states<br/>
your name and what the program does. Follow the standard “Javadoc” commenting<br/>
style (/** ……. */) for formatting your comments.<br/>
• YOU MUST PROVIDE COMMENTS for EVERY method that is included in your<br/>
class. Follow the standard “Javadoc” commenting style (/** ……. */) for formatting<br/>
your comments and include @param for each parameter and @return if there is a return<br/>
type that is not void. You should also include Javadoc comments before each constructor.<br/>
• You do not need to finish writing the entire class before you can start testing it.<br/>
• Programs that do not compile will receive an automatic grade of “F”.<br/>
Submission instructions:<br/>
You need to submit your programs electronically on Canvas.<br/>
Please use a named package for each of your assignment. For example, for assignment 2,<br/>
create a new package and name your package as assg2_yourPirateId (use lower case for<br/>
4<br/>
your pirate id), such as assg2_smithj19. You also need to include a statement such as<br/>
“package assg2_smithj19;” at the beginning of each of your .java file (it will be<br/>
automatically generated in Eclipse if you create the class inside the given package). Please<br/>
follow this naming convention exactly for all future assignments. You will be deducted<br/>
points for not doing so.<br/>
When you submit your files to Canvas, please submit a zip file with your package folder<br/>
inside the zip file. The package folder should include only .java files (make sure you<br/>
include .java files, not .class files). The name of the folder should match with your<br/>
package name. (You can use 7-zip software to zip files/folder). Once your zip file is<br/>
unzipped, it will generate a folder that matches your package name.</p>

Contact Email: Contact@assignmentchef.com