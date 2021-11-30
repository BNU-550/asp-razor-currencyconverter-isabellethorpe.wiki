# ASP.net Web Apps Logbook 2

## Task 1 Razor Pages Movies (8 Marks)

## Background

Create two different apps with razor pages and MVC that allows a user to add a movie including the title, release date, genre and price to a database. The user will be able to view the details of the individual movies, and edit or delete them if they wish to.

***

_Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:_

_ASP.NET Core 5.0 Razor Pages Movies Tutorial_

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded (CRUD) the model 
4. Added your 3 favourite movies

<img src="https://github.com/BNU-550/asp-mvc-movies-isabellethorpe/blob/main/HomePage.jpg"  width="600"/>
<img src="https://github.com/BNU-550/asp-mvc-movies-isabellethorpe/blob/main/MovieList.jpg"  width="600"/>
<br>

## [**Code for ASP Razor Movies**](https://github.com/BNU-550/asp-razor-movies-isabellethorpe/tree/main/ASP-Razor-Movies)

***

## Task 2 MVC Movies (8 Marks)

_Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:_

_ASP.NET Core 5.0 MVC Movies Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_

1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

_Screenshot your code and working UI where appropriate_

<img src="https://github.com/BNU-550/asp-razor-movies-isabellethorpe-1/blob/master/HomePage.jpg"  width="600"/>
<img src="https://github.com/BNU-550/asp-razor-movies-isabellethorpe-1/blob/master/MovieList.jpg"  width="600"/>
<br>

## [**Code for ASP MVC Movies**](https://github.com/BNU-550/asp-razor-movies-isabellethorpe-1/tree/master)

***

## Evaluation

1. Extension: Styling on table and buttons
2. Improvement: Offer to search a movie
3. Improvement: More test data, could have been implemented using DbInitialiser
4. Improvement: Could add ascending or descending by title etc
5. Improvement: If there were many movies, pages would be useful

***

## Task 3 Razor Pages Contoso (10 marks)

_Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:_

_ASP.NET Core 5.0 Razor Pages Contoso Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_

5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model
8. Initialised a database and seeded the database

_Use test data where the first five student names are people you know._

_Screenshot your code and working UI where appropriate_

<img src="https://github.com/BNU-550/asp-razor-contoso-isabellethorpe/blob/master/ContosoRazor.jpg"  width="600"/>
<br>

## [**Code for ASP Razor Contoso**](https://github.com/BNU-550/asp-razor-contoso-isabellethorpe)

***

## Task 4 MVC Contoso (10 marks)

_Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:_

_ASP.NET Core 5.0 MVC Contoso Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_

5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model
8. Initialised a database and seeded the database 

_Use test data where the first five student names are people you know._

_Screenshot your code and working UI where appropriate_

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/ContosoMVC.jpg"  width="600"/>
<br>

## [**Code for ASP MVC Contoso**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe)

***

## Evaluation

1. Improvement: Add table and button styling
2. Improvement: Remove time as it is 00:00:00 on each
3. Improvement: Changed LastName to "Last Name" to make it more user friendly

***

## Question 5 (1 mark)

_Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?_

Entity Framework helps to reduce development time and development cost. It provides auto-generated code and allows developers to visually design models and mapping of databases. It allows easy mapping of Business Objects. It helps to perform fast CRUD operations in .NET Applications, which direct database querying does not have. ParTech Media (2020)

## Question 6 (6 marks)

_Research the following concepts and explain in your own words what they are and how they differ from each other_

_* Database First_
_* Model First_
_* Code First_
<br>

•	**Database First**

Database first allows you to use Entity Framework (EF). EF designer provides an interface by generating a data model from the classes and properties which correspond to existing database objects such as tables and columns.

•	**Model First**

Creating a model first in an edmx. File using EF. This file stores model and mapping information. This works if you don’t have a database yet. The EF designer generates statements to create the database.

•	**Code First**

Code your own classes and properties first that correspond to tables and columns. You can use your code to create the database using code first migrations to automate the process producing the database. Migrations also allow you to update the synchronisation of your database schema changes when your data model changes. You can choose code first for new development unless you want to use a graphical designer to model database objects and relationships. 

EF designer only works with Database First and Model First. Project dependent, it may be better suited to avoid Entity Framework designer (code first). This could be if you need more control of your project/ database. (ajcvickers, 2020)

## Question 7 (2 mark): 

_Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?_

In ASP.NET Razor pages we are writing our code first and implementing EF to create the database from our code. 
<br>

***

### References

ajcvickers (2020). _Creating a Model - EF6._ [online] docs.microsoft.com. Available at: https://docs.microsoft.com/en-us/ef/ef6/modeling/ [Accessed 20 Oct. 2021].

ParTech Media (2020). _Introduction to Entity Framework_. [online] www.partech.nl. Available at: https://www.partech.nl/nl/publicaties/2020/11/introduction-to-entity-framework# [Accessed 20 Oct. 2021].