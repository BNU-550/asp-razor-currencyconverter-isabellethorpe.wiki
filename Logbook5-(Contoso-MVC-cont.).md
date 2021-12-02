# ASP.Net Web Applications

## Task 1 (18 marks) – Tutorial Work

## Background 

Continue Contoso MVC by dropping the database, recreating the database seeded with new data and applying a new migration (using the “Drop and Re-create database” approach).

***

_Complete the steps outlined on the ASP.NET Razor Pages tutorial – steps 4-5:_

•	Migrations

•	Create a complex data model

_Provide evidence of the following in the form of screenshots:_

### Migrations:

-	Initial migration successfully created

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/InitialCreate.JPG
" width="600"/>

-	Database successfully dropped

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/DataBase%20dropped.JPG
" width="600"/>




-	Remove the EnsureCreated() option and show that the app still runs successfully

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Removed%20EnsureCreated.JPG" width="600"/>


### Complex data model:

-	Demonstrate the addition of data annotations on the model

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Data%20Annotations.JPG" width="600"/>
<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Customise%20Data%20Model.JPG" width="600"/>
<br>

### [**Code for Student Data Annotations including use of regular expressions**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Models/Student.cs)


-	Show that times are no longer visible on the Student listings for “Enrollment date”

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Student%20Index%20Sorted.JPG" width="600"/>

-	Show client-side validation working on the Create New Student page

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/User%20Validation%20on%20fields.JPG" width="600"/>

-	Successfully create and apply a new database migration 

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Added%20Complex%20Data%20model.jpg" width="600"/>

-	Update existing entities and create all new entities specified in tutorial

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Added%20all%20new%20entities.jpg" width="600"/>

### [**Code for models folder**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/tree/master/Models)

-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Added%20Complex%20Data%20model.jpg" width="600"/>
<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Dropped%20and%20updated%20new%20database.jpg" width="600"/>
<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Complex%20Data%20Model%20Database%20.jpg" width="600"/>

### [**Code for DbInitialiser**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/tree/master/Models)

<br>

### [**Code**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe)

/////
Derek says to 
use the following:

https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions/mvc-music-store/mvc-music-store-part-6

/////