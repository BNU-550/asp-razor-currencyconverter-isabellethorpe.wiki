# ASP.Net Software Tools

## Question 1 (12 marks) – _Explain Git_

1. _What is it?_
2. _What is commit, push and pull_
3. _What is clone_
4. _What is branching_
5. _What is a pull request_
6. _What is an Issue_

1 - Git is a distributed version control system.

2 - You can commit your work (save the current version), and then push it up to your repository (from your local device to online). There you can have many versions saved of your work with commit messages to allow you to know which version is which. This means if we make a mistake we are able to find previously saved versions of our work. You can pull a version to your local repo or online. You pull your updates from local drive or online repo.

3 - Cloning allows your to clone a repository on to your local file system or vice versa.

4 - Each developer saves changes their own local code repository. As a result, there can be many different changes based off the same commit. Git provides tools for isolating changes and later merging them back together. Branches, which are lightweight pointers to work in progress, manage this separation. Once work created in a branch is finished, it can be merged back into the team's main (or trunk) branch.

5 - Pull requests combine the review and merge of code into a single collaborative process. Once a feature is added or a bug is fixed, the developer creates a pull request to begin the process of merging the changes into the upstream branch. Other team members are then given the opportunity to review and approve the code before it is accepted. Use pull requests to review works in progress and get early feedback on changes, (mijacobs, 2021).

6 - Issues let you track your work on GitHub, where development happens. When you mention an issue in another issue or pull request, the issue's timeline reflects the cross-reference so that you can keep track of related work. To indicate that work is in progress, you can link an issue to a pull request. When the pull request merges, the linked issue automatically closes, (GitHub, 2021).

## Question 2 (2 marks) – _Explain what code “minification” is and why it is useful._ 

Minification is the process of minimising code and markup in your web pages and script files. It’s one of the main methods used to reduce load times and bandwidth usage on websites. Minification dramatically improves site speed and accessibility, directly translating into a better user experience. It’s also beneficial to users accessing your website through a limited data plan and who would like to save on their bandwidth usage while surfing the web, (Imperva, 2019).

## Question 3 (4 marks) – _Explain what Bootstrap is_ 
_Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?_

Bootstrap is a potent front-end framework used to create modern websites and web apps. It’s open-source and free to use, yet features numerous HTML and CSS templates for UI interface elements such as buttons and forms. Bootstrap also supports JavaScript extensions, (Bacingar, 2015).

Software engineers use Bootstrap for a number of different reasons. It is easy to set up and master, it has a lot of components, a good grid system (you can use up to 12 columns to create content alignment), styling for many HTML elements ranging from typography to buttons, as well as support of JavaScript plugins, making it even more flexible.

Bootstrap is great for creating layouts, as its responsive CSS is designed to conform to different devices. It can be employed to ensure consistency, eliminate cross-browser issues, and so on, (M.O., Jacob Thornton, and Bootstrap, 2020).

## Question 4 (2 mark) – _User Sign Up and Login_
_Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?_

With ASP.NET you can use "Identity" which is an API that supports login functionality in ASP.NET Core MVC web application. Login information will be saved in identity. Identity can also be configured to use the SQL Server database, (Baquero, 2021). ASP.NET Core provides many tools and libraries to secure your apps including built-in identity providers, making sign up and login in a lot more secure than building your own, not to mention a lot less time consuming, (Rick-Anderson, 2021).

## Question 5 (2 marks) – _What does the question mark (?) in the following method declaration mean?_

```java
{
    public ActionResult Details(int? id)
}
```

You are creating a nullable integer - one which can contain the same range of values, but can also contain null.

## Question 6 (8 marks) – _demonstrate your understanding of MVC_

_a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm._

_b) Where should your business logic predominantly reside (Models, Views, or Controllers)?_

_c) Can you use C# code in your Views? (yes/no – and then explain)_

_d) Explain the MVVM design pattern used by Razor Pages_

***

### **a)**

### Controllers: 

•	Is responsible for controlling the way that a user interacts with an MVC application

•	Contains the flow control logic for an ASP.NET MVC application

•	Determines what response to send back to a user when a user makes a browser request

•	A controller is just a class (e.g. C#)

•	Controller actions e.g. Index() are exposed by a controller class e.g. HomeController() – these will be accessible on URL’s in the browser 

### Views:

•	Controller actions e.g. Index() return a view

•	Contains the HTML markup and content that is sent to the browser 

•	The equivalent of a page when working with an ASP.NET MVC application, similar to razor page in .NET Core


### Models:
•	Contains all the application logic that is not contained in a view or a controller

•	The model should contain all application business logic, validation logic, and database access logic

•	A view should contain only logic related to generating the user interface. A controller should only contain the bare minimum logic required to return the right view or redirect the user to another action (flow control). Everything else should be contained in the model

•	In general, you should strive for fat models and skinny controllers

### **b)** 

Business logic should be contained within models

### **c)**

Views can also be deemed as pages. A view is an HTML template with embedded Razor markup. Razor markup is code that interacts with HTML markup to produce a webpage that's sent to the client.

In ASP.NET Core MVC, views are .cshtml files that use the C# programming language in Razor markup. Usually, view files are grouped into folders named for each of the app's controllers. 

In ASP.NET Core Razor Pages, the C# is kept "behind" the page.

### **d)**

Model-View-ViewModel (MVVM) is a structural design pattern that separates objects into three distinct groups:

Models hold application data. They’re usually structs or simple classes.
Views display visual elements and controls on the screen. They’re typically subclasses of UIView.
View models transform model information into values that can be displayed on a view. They’re usually classes, so they can be passed around as references.

It’s very similar to Model-View-Controller (MVC). Note that the class diagram at the top of this page includes a view controller; view controllers do exist in MVVM, but their role is minimized.

MVVM pattern in Razor Pages has the code-behind as the ViewModel and is tightly coupled with the web logic with OnGet and OnPost methods, (Greene, 2021).

***

### References

Bacingar, T. (2015). _What is Bootstrap? A Short Bootstrap Tutorial on the What, Why, and How._ [online] Toptal Engineering Blog. Available at: https://www.toptal.com/front-end/what-is-bootstrap-a-short-tutorial-on-the-what-why-and-how [Accessed 21 Oct. 2021].

Baquero, R. (2021). _ASP.NET Login and Registration using Identity._ [online] FreeCode Spot. Available at: https://www.freecodespot.com/blog/asp-net-core-identity/ [Accessed 21 Oct. 2021].

GitHub (2021). About issues. [online] GitHub Docs. Available at: https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues [Accessed 21 Oct. 2021].

Greene, J. (2021). _Design Patterns by Tutorials, Chapter 3: Model-View-Controller Pattern_. [online] raywenderlich.com. Available at: https://www.raywenderlich.com/books/design-patterns-by-tutorials/v3.0/chapters/3-model-view-controller-pattern [Accessed 21 Oct. 2021].

Imperva (2019). _What is Minification | Why minify JS, HTML, CSS files | CDN Guide | Imperva._ [online] Learning Center. Available at: https://www.imperva.com/learn/performance/minification/ [Accessed 21 Oct. 2021].

mijacobs (2021). _What is Git? - Azure DevOps_. [online] docs.microsoft.com. Available at: https://docs.microsoft.com/en-us/devops/develop/git/what-is-git [Accessed 21 Oct. 2021].

M.O., Jacob Thornton, and Bootstrap (2020). _Grid system._ [online] getbootstrap.com. Available at: https://getbootstrap.com/docs/4.0/layout/grid/ [Accessed 21 Oct. 2021].

Rick-Anderson (2021a). _Overview of ASP.NET Core Security._ [online] docs.microsoft.com. Available at: https://docs.microsoft.com/en-us/aspnet/core/security/?view=aspnetcore-5.0 [Accessed 21 Oct. 2021].