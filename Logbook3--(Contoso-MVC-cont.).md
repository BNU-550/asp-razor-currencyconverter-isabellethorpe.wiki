# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding

## Background

Continuing Contoso MVC to have a student details page which allows the user to see individual students enrolment date, course title and course grade. Furthermore, on the Student Index page, the user can now search for specific students through both the search bar, or page by page. The user can decide how they would like to view the Student Index list from either alphabetically by last name ascending/descending or enrolment date ascending/descending. A statistics page has also been added for the number of students who enrolled on a specific date.

***

_Research and explain what ASP.NET Scaffolding is and why it is useful_

Scaffolding is a technique used by many MVC frameworks like ASP.NET, to generate code for basic CRUD (create, read, update, and delete) operations against your database effectively. Further you can edit or customize this auto generated code according to your need.

Similarly in ASP.NET Core scaffolding is a technique used to generate code at design time to support a number of common application scenarios when working with Entity Framework Core. The code generation tool is available as a NuGet package.

Scaffolding consists of page templates, entity page templates, field page templates, and filter templates. These templates are called Scaffold templates and allow you to quickly build a functional data-driven Website.

## Task 2 (8 marks) – Showing Related Data

_Modify the Student Details page so that it shows the student details together with_
_their enrolled course details on the one page/view_

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Showing%20Related%20Data.JPG" width="600"/>
<br>

## [**Code for Student Details**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Views/Students/Details.cshtml)

***

## Task 3 (4 marks) Overposting

_Explain what over posting is and how to protect against it._

Overposting is when a post to a Secret form value occurs. This is unwanted as you don't want the web page to set the Secret property. This could be done by a hacker using a tool such as fiddler. Without the Bind attribute limiting the fields that the model binder uses when it creates an instance, the model binder would pick up on that/a Secret value and use it to create the instance which the hacker specified.

This would then update the field in your database to something unwanted. This unwanted data can be used to modify state on the server. For example, a malicious user can set an IsAdmin field to true, even though you didn't render a form field for it. The model binder will dutifully bind the value to the request.

We use the Bind attribute protects against over-posting in create scenarios. The Bind attribute limits the fields that the model binder uses when it creates an instance. You can prevent overposting in edit scenarios by reading the entity from the database first and then calling TryUpdateModel, passing in an explicit allowed properties list. (Lock, 2020)

An alternative way to prevent overposting that's preferred by many developers is to use view models rather than entity classes with model binding. Include only the properties you want to update in the view model. (Rick-Anderson, 2021)

## Task 4 (20 marks) – Sort, Filter, Paging and Group

_Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages) - MVC chosen_

_Provide evidence for the following in the form of screenshots:_

-	Sorting students (by last name)

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Student%20Index%20Sorted.JPG" width="600"/>

-	Searching or filtering students & Paging the student results

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Filtering.JPG" width="600"/>

-	Student statistics page

<img src="https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Enrollment%20Statistics.JPG" width="600"/>
<br>

## [**Code for StudentsController.cs**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Controllers/StudentsController.cs)

## [**Code for EnrollmentDateGroup.cs**](https://github.com/BNU-550/asp-mvc-contoso-isabellethorpe/blob/master/Models/EnrollmentDateGroup.cs
)

***

## Evaluation

1. Extension: Added user friendly table (especially on enrolment statistics), and buttons
2. Extension: Made Initial data more relevant to computing course in UK Made Initial data more relevant to computing course in UK
3. Extension: Ensured column headings reflect user needs not database
4. Improvement: Would be nice to be able to have a functioning Courses page
5. Improvement: Proper navigation between pages

***

### References

Lock, A. (2020). _Preventing mass assignment or over posting with Razor Pages in ASP.NET Core._ [online] Andrew Lock | .NET Escapades. Available at: https://andrewlock.net/preventing-mass-assignment-or-over-posting-with-razor-pages-in-asp-net-core/ [Accessed 15 Oct. 2021].

Rick-Anderson (2021). _Tutorial: Implement CRUD Functionality - ASP.NET MVC with EF Core._ [online] docs.microsoft.com. Available at: https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0 [Accessed 15 Oct. 2021].