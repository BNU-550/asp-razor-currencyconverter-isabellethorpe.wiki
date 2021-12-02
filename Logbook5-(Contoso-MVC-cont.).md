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

***


-	Show that times are no longer visible on the Student listings for “Enrollment date”

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Student%20Index%20Sorted.JPG" width="600"/>

-	Show client-side validation working on the Create New Student page

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/User%20Validation%20on%20fields.JPG" width="600"/>

-	Successfully create and apply a new database migration 

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Added%20Complex%20Data%20model.jpg" width="600"/>

-	Update existing entities and create all new entities specified in tutorial

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Added%20all%20new%20entities.jpg" width="600"/>
<br>

### [**Code for models folder**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/tree/master/Models)

***

-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Added%20Complex%20Data%20model.jpg" width="600"/>
<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Dropped%20and%20updated%20new%20database.jpg" width="600"/>
<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Complex%20Data%20Model%20Database%20.jpg" width="600"/>
<br> 

### [**Code for DbInitialiser**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/tree/master/Models)

***

## Evaluation

Whilst completing the Microsoft tutorial I noticed code duplication for Instructor that could have been inherited had we created a Person entity that could have been either a student or an Instructor. I did not have time to rectify this but to note that is how I would have gone forward with it. 

I also regret not having changed "Course" to "Modules" to reflect a UK education system but I did my best to break the courses down into relevant subjects. 

I ran into an issue towards the end of the tutorial whilst trying to build. The error message was "the entity type 'identityuserlogin<string>' requires a primary key to be defined". I fixed it by implementing " base.OnModelCreating(modelBuilder);" into the "OnModelCreating". The solution was found here: https://stackoverflow.com/questions/39798317/identityuserloginstring-requires-a-primary-key-to-be-defined-error-while-addi/39801779

Overall I'm pleased to have taken the application to the "end" as it'll be useful for SnackShack. 
