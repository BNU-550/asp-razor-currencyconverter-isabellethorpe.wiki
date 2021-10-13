# ASP.NET Web Applications
Logbook 1 (Unit 2) - Currency Converter


## Task 1 (4 marks)

Create a simple Razor Pages script that lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Pages/Index.cshtml 

<p float="left">
Initial Page including styled placeholders <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Initial%20Page.png" width="300"/>

Name input validation <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Sign%20in%20name%20Validation.png" width="300"/>

Email Validation <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Email%20%40%20validation.png" width="300"/>

Before registration <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Sign%20in%20before%20press%20register.png" width="300"/>

After registration with user feedback, successful registration <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/User%20feed%20back%2C%20successful%20register.png" width="300"/>
</p>

## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Pages/CurrencyConverter.cshtml

<p float="left">
Initial Page <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Currency%20Converter%20page.png" width="300"/>

Validatuin for numeric field <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Validation%20for%20numeric%20field%20.png" width="300"/>

Validation for Negative numeric <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Validation%20for%20negative%20number.png" width="300"/>

User feedback, successful conversion <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/User%20feedback%2C%20successful%20conversion.png" width="300"/>
</p>

## Question 3 (2 markS)

Explain the difference between client-side code and server-side code.

<i>Client-Side Technology is downloaded to the client machine and executed by the client browser using HTML and formatting languages i.e. CSS. This allows the user to see an interface and navigate. An example of a client-side scripting language is JavaScript.</i>

<i>Server-Side code or scripting is executed on a server and provides connectivity to the database. It implements the system's business logic and generates dynamic web pages. Examples of these languages are PHP, and Python.</i>

## Question 4 (2 marks)
What is the purpose of a database in a web application?

<i>A database is an organized collection of data stored and accessed electronically from a computer system therefore it is useful in web applications to be able search, sort, filter, and present information based upon web requests from users. In the case of ASP scripts and .NET environment, you can retrieve, update, insert and delete records.</i>

## Question 5 (4 marks)
Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)

Old School Web Forms
•Choose File, New, Web Site from menu
•New Web Site dialog box appears
•Ensure C# template chosen from list on left
•Also ensure .NET Framework 4.5 selected
from drop-down list at top of page
•Select: ASP.NET Empty Web Site
•Give site a meaningful name
•Save it in an appropriate folder
•Navigate using browse button
Empty Websites v. Web Forms
It is possible to create either ‘empty websites’ or
‘web forms’ projects
• Web Forms are full-featured websites, with much
of the infrastructure already in place.
• Empty Web Sites are skeletal with stripped-down
web.config files but do not clutter your site with
pre-generated files and settings.