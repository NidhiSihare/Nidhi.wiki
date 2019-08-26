Welcome to the Nidhi wiki!
steps to design automation framework  from scretch
1.You have to create a maven project from  command prompt:
2.Import the project into the eclipse.
3.Add all the required dependencies.
a)selenium webdriver/standalone server
b)TestNg
c)Log4j
d)extentreport
# # ## ### ****1. * 1. * ****4.Create the base class and put all the methods which are common across all the test methods(testcase).
5.and follow the page object model(means for each page of the web application  you should have 2 corresponding java class
under two different packages 
a)objectrepositary:java class which will contain all the objects(elements) of the corresponding class and constructor and associated methods
b)Testcases:This class will contain the testcase of the corresponding pages.
6.
6.


