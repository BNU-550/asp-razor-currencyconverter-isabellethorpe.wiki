# ASP.NET Web Applications
Logbook 1 (Unit 2) - Currency Converter - By Isabelle Thorpe 


## Task 1 (4 marks)

_Create a simple Razor Pages script that lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough._ 

_Make sure that your form can only accept a valid email address, and displays a suitable error message if no name_
_is entered._ 

<p float="left">

* Initial Page including styled placeholders <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Initial%20Page.png" width="300"/>

* Name input validation <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Sign%20in%20name%20Validation.png" width="300"/>

* Email Validation <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Email%20%40%20validation.png" width="300"/>

* Before registration <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Sign%20in%20before%20press%20register.png" width="300"/>

* After registration with user feedback, successful registration <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/User%20feed%20back%2C%20successful%20register.png" width="300"/>
</p>
<br>

## [**Code for Index.cshtml**](https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Pages/Index.cshtml)

***

## Task 2 (4 marks)

_Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script._ 

<p float="left">

* Initial Page <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Currency%20Converter%20page.png" width="300"/>

* Validation for numeric field <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Validation%20for%20numeric%20field%20.png" width="300"/>

* Validation for negative numeric <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/Validation%20for%20negative%20number.png" width="300"/>

* User feedback, successful conversion <br>
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/SS's%20currency%20converter%20/User%20feedback%2C%20successful%20conversion.png" width="300"/>
</p>

## [**Code for CurrencyConverter.cshtml**](https://github.com/BNU-550/asp-razor-currencyconverter-isabellethorpe/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Pages/CurrencyConverter.cshtml)

***

## Black Box Testing for Currency Converter Page

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid number | USD = -1 | Error Message | Error Message | Error Message: "Please enter a number above 0" |
| 02 | Invalid/no number | USD = 0.00 | Error Message | Error Message | Error Message: "Please fill in this field" |
| 03 | Positive number | USD = 10 | JPY = 1134.00 | JPY = 1134.00 | User feedback message: "Your currency has been converted!" |

## Evaluation

1. Extension: Styling on placeholders
2. Extension: Blackbox testing
3. Improvement: Offering the user a drop-down list of currencies
4. Improvement: Using the live currency exchange rate instead of hardcoding
5. Improvement: Display the exchange rate used

***

## Question 3 (2 markS)

_Explain the difference between client-side code and server-side code._

**Client-Side** Technology is downloaded to the client machine and executed by the client browser using HTML and formatting languages i.e. CSS. This allows the user to see an interface and navigate. An example of a client-side scripting language is JavaScript.

**Server-Side** code or scripting is executed on a server and provides connectivity to the database. It implements the system's business logic and generates dynamic web pages. Examples of these languages are PHP, and Python.

## Question 4 (2 marks)

_What is the purpose of a database in a web application?_

A database is an organized collection of data stored and accessed electronically from a computer system therefore it is useful in web applications to be able to search, sort, filter, and present information based upon web requests from users. In the case of ASP scripts and .NET environment, you can retrieve, update, insert and delete records.

## Question 5 (4 marks)

_Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)_

Although both ASP.NET Webforms and ASP.NET Core Razor are both frameworks, “Web Forms was never designed to support a loosely coupled approach to web development. The framework was primarily designed to emulate the desktop development experience as much as possible” (Brind, 2019). Furthermore, Web forms do not provide structure, markup, and server-side code are in two different files, this means if you want to add a data layer, you will have to build one yourself. Creating a data layer is time-consuming and costly. (Guevara, 2020)
<br>

When Microsoft launched .NET Core in 2016, they provided a lighter weight framework, designed to have no dependencies on Windows, so that it can work on other platforms. .NET Core is “modular in design, enabling the developer to choose the components that they need, rather than being saddled with the overhead of everything in one bucket” (Brind, 2019). It is also easier to learn as it has modern, clean syntax, thus providing speed for earlier on developers. 
<br>

Specifically, within ASP.NET Core, you use Razor pages. A Razor Page is very similar to the “view” component of ASP.NET MVC The Razor Pages framework provides the developer with full control over rendered HTML. And you do not need to have any knowledge or understanding of MVC to work with Razor Pages.
<br>

***

### References

Brind, M. (2019). _Razor Pages the Natural Successor to WebForms._ [online] Telerik. Available at: https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms [Accessed 13 Oct. 2021].

Guevara, W. (2020). _Should you still be using ASP.NET Web Forms in 2021?_ [online] ThatSoftwareDude.com. Available at: https://www.thatsoftwaredude.com/content/10371/should-you-still-be-using-aspnet-web-forms-in-2021 [Accessed 13 Oct. 2021].
