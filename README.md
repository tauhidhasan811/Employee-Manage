# Employee-Manage

This ASP.NET Core project, "Employee-Manage," serves as a foundational example for building web applications.
It showcases fundamental features and the typical setup required for ASP.NET Core development.
This is a good starting point for learning or demonstrating basic web application architecture.

## Step-by-step Run Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/tauhidhasan811/Employee-Manage
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd Employee-Manage
    ```
3.  **Restore NuGet packages:**
    ```bash
    dotnet restore
    ```
4.  **Build the project:**
    ```bash
    dotnet build
    ```
5.  **Run the application:**
    ```bash
    dotnet run
    ```
6.  **Open your web browser** and navigate to `https://localhost:5001` (or the port specified in your `launchSettings.json`).

## Folder Structure

```
root
  | ---> RezorPageTutrioal
  |      | ---> Pages
  |      |      | ---> Employees
  |      |      |      | ---> Delete.cshtml
  |      |      |      | ---> Delete.cshtml.cs
  |      |      |      | ---> Details.cshtml
  |      |      |      | ---> Details.cshtml.cs
  |      |      |      | ---> Edit.cshtml
  |      |      |      | ---> Edit.cshtml.cs
  |      |      |      | ---> Index.cshtml
  |      |      |      | ---> Index.cshtml.cs
  |      |      | ---> Shared
  |      |      |      | ---> _DisplayEmployeePartial.cshtml
  |      |      |      | ---> _Layout.cshtml
  |      |      |      | ---> _ValidationScriptsPartial.cshtml
  |      |      | ---> V2
  |      |      |      | ---> Create.cshtml
  |      |      |      | ---> Create.cshtml.cs
  |      |      |      | ---> Delete.cshtml
  |      |      |      | ---> Delete.cshtml.cs
  |      |      |      | ---> Details.cshtml
  |      |      |      | ---> Details.cshtml.cs
  |      |      |      | ---> Edit.cshtml
  |      |      |      | ---> Edit.cshtml.cs
  |      |      |      | ---> Index.cshtml
  |      |      |      | ---> Index.cshtml.cs
  |      |      | ---> Error.cshtml
  |      |      | ---> Error.cshtml.cs
  |      |      | ---> Index.cshtml
  |      |      | ---> Index.cshtml.cs
  |      |      | ---> NotFound.cshtml
  |      |      | ---> NotFound.cshtml.cs
  |      |      | ---> Privacy.cshtml
  |      |      | ---> Privacy.cshtml.cs
  |      |      | ---> _ViewImports.cshtml
  |      |      | ---> _ViewStart.cshtml
  |      | ---> View Components
  |      |      | ---> HeadCount
  |      |      |      | ---> Default.cshtml
  |      |      |      | ---> Default.cshtml.cs
  |      | ---> AppDbContext.cs
  |      | ---> Program.cs
  | ---> RazorPagesToutrial.Models
  |      | ---> Dept.cs
  |      | ---> DeptHeadCount.cs
  |      | ---> Employee.cs
  | ---> RazorPagesTutrioal.Services
  |      | ---> AppDbContex.cs
  |      | ---> IEmployeeRepository.cs
  |      | ---> MockEmployeeRepository.cs.cs
  |      | ---> SQLEmployeeRepository.cs
  | ---> LICENSE
  | ---> MockEmployeeRepository.cs
  | ---> README.md
```

## File Descriptions

*   **LICENSE**: This code is the Boost Software License, Version 1.0. It grants broad permissions to use, copy, modify, and distribute the software freely. Key requirements include retaining copyright notices and disclaimers. The license explicitly disclaims all warranties and liabilities.
*   **MockEmployeeRepository.cs**: This code defines a mock repository for `Employee` objects, implementing the `IEmployeeRepository` interface. It provides a hardcoded list of sample employees for testing or development purposes. The `GetAllEmployees` method is intentionally left unimplemented, indicating it's a placeholder.
*   **README.md**: This ASP.NET Core project, "Employee-Manage," serves as a foundational example for building web applications. It showcases fundamental features and the typical setup required for ASP.NET Core development. This is a good starting point for learning or demonstrating basic web application architecture.
*   **RazorPagesToutrial.Models\Dept.cs**: This code defines an enumeration `Dept` within the `RazorPagesToutrial.Models` namespace. It represents a fixed set of possible department values: `None`, `HR`, `IT`, and `Payroll`. This enum is likely used to strongly type department selections in a Razor Pages application, improving code readability and preventing invalid department assignments.
*   **RazorPagesToutrial.Models\DeptHeadCount.cs**: This C# code defines a `DeptHeadCount` class within the `RazorPagesToutrial.Models` namespace. Its purpose is to represent a department's headcount. It contains two properties: `Department`, which likely refers to a `Dept` object holding department details, and `Count`, an integer representing the number of employees in that department.
*   **RazorPagesToutrial.Models\Employee.cs**: This `Employee` class defines the data model for an employee in a Razor Pages application. It includes properties like `Id`, `Name`, `Email`, and `Department`. Data validation attributes are used to enforce requirements such as a non-empty name, a minimum name length, and a valid email format. The `PhotoPath` is optional.
*   **RazorPagesTutrioal.Services\AppDbContex.cs**: This C# code defines `AppDbContext`, a class that acts as the primary access point for a database within an Entity Framework Core application. It inherits from `DbContext` and configures the database connection using dependency injection. The `DbSet<Employee>` property exposes the `Employee` entity, enabling CRUD operations on the employee data stored in the database.
*   **RazorPagesTutrioal.Services\IEmployeeRepository.cs**: This C# interface defines the contract for an employee repository. It outlines methods for common data operations on `Employee` objects, including retrieving all employees, a specific employee by ID, adding, updating, and deleting employees. It also includes a method to retrieve employee counts grouped by department.
*   **RazorPagesTutrioal.Services\MockEmployeeRepository.cs.cs**: This code implements an in-memory repository for `Employee` objects. It serves as a mock data source for an application, providing a predefined list of employees. The `MockEmployeeRepository` class implements the `IEmployeeRepository` interface, offering methods to retrieve all employees or a specific employee by ID. It's useful for testing and development without needing a real database.
*   **RazorPagesTutrioal.Services\SQLEmployeeRepository.cs**: This C# code implements an `SQLEmployeeRepository` that interacts with a SQL database via `AppDbContext`. It provides methods for CRUD operations on `Employee` entities, including adding, deleting, retrieving a single employee, and retrieving all employees. It also includes functionality to count employees by department.
*   **RezorPageTutrioal\AppDbContext.cs**: This `AppDbContext` class is a placeholder for a database context. It's intended to be used with an Object-Relational Mapper (ORM) like Entity Framework Core. This class will define the connection to your database and the collections of entities (tables) within it.
*   **RezorPageTutrioal\Program.cs**: This C# code configures a web application using ASP.NET Core Razor Pages. It sets up dependency injection for an `IEmployeeRepository` and the `AppDbContext` for database operations. The application also configures routing to use lowercase URLs with trailing slashes and enforces HTTPS. Finally, it builds and runs the application, handling development and production environments.
*   **RezorPageTutrioal\Pages\Error.cshtml**: This Razor Page displays a user-friendly error message when an unhandled exception occurs during request processing. It conditionally shows a request ID for debugging purposes. The page also advises against enabling detailed error information in production environments due to security risks.
*   **RezorPageTutrioal\Pages\Error.cshtml.cs**: This Razor Pages model handles displaying error information to the user. It retrieves and displays the `RequestId` for debugging purposes. The `ShowRequestId` property conditionally renders the ID. The `OnGet` method populates the `RequestId` when the error page is requested.
*   **RezorPageTutrioal\Pages\Index.cshtml**: This Razor Page (`Index.cshtml`) serves as the homepage for an ASP.NET Core web application. It displays a dynamic welcome message retrieved from the `IndexModel` and provides a link to learn more about ASP.NET Core development. The `text-center` class styles the content to be centered on the page.
*   **RezorPageTutrioal\Pages\Index.cshtml.cs**: This C# code defines the backend logic for an ASP.NET Core Razor Page named `Index`. Its primary purpose is to set a dynamic `Message` property that will be displayed on the corresponding `Index.cshtml` page. Specifically, `OnGet()` is executed when the page is requested, and it populates the `Message` with a greeting and the current time.
*   **RezorPageTutrioal\Pages\NotFound.cshtml**: This Razor Page displays a "Not Found" message when a requested resource is unavailable. It provides a link back to the Employees Index page, allowing users to navigate to a known location. The page is designed for user-friendly error handling within the application.
*   **RezorPageTutrioal\Pages\NotFound.cshtml.cs**: This C# code defines a Razor Page model for handling "Not Found" scenarios. The `NotFoundModel` class inherits from `PageModel`, indicating it's part of an ASP.NET Core Razor Pages application. The `OnGet()` method is a handler for GET requests, typically used to display the "Not Found" page content. This page is likely displayed when a requested resource or route is not found by the application.
*   **RezorPageTutrioal\Pages\Privacy.cshtml**: This Razor Page displays the website's privacy policy. It's a static page with a title "Privacy Policy" and a placeholder message encouraging users to detail their site's privacy practices. The `@page` directive marks it as a Razor Page, and `@model PrivacyModel` indicates it's associated with a backend model for potential data handling.
*   **RezorPageTutrioal\Pages\Privacy.cshtml.cs**: This C# code defines a Razor Page model for a privacy policy. It's part of an ASP.NET Core application, indicated by the `Microsoft.AspNetCore.Mvc.RazorPages` namespace. The `PrivacyModel` class handles the logic for the privacy page, and its `OnGet` method is executed when the page is requested. It also includes basic logging functionality.
*   **RezorPageTutrioal\Pages\_ViewImports.cshtml**: This `.cshtml` file acts as a central import for Razor Pages in the `RezorPageTutrioal` application. It makes the `RezorPageTutrioal` namespace and ASP.NET Core MVC tag helpers available across all pages within the `Pages` directory. This promotes code reuse and simplifies page development by pre-importing common elements.
*   **RezorPageTutrioal\Pages\_ViewStart.cshtml**: This Razor Pages file sets the default layout for all pages in the `Pages` directory. Any Razor Page that doesn't explicitly specify its own layout will inherit the structure defined in `_Layout.cshtml`. This ensures a consistent look and feel across your application.
*   **RezorPageTutrioal\Pages\Employees\Delete.cshtml**: This Razor Page handles the deletion of an employee. It displays the employee's details for confirmation before proceeding. A "Yes" button submits a POST request to delete the employee, while a "No" button navigates back to the employee list. The page specifically hides action buttons in the partial view to prevent accidental deletion.
*   **RezorPageTutrioal\Pages\Employees\Delete.cshtml.cs**: This C# Razor Page handles the deletion of an employee. It retrieves employee details using an `IEmployeeRepository` for display and then processes the deletion request via an HTTP POST. If the employee is not found or deletion fails, it redirects to a "NotFound" page; otherwise, it redirects to the employee index page.
*   **RezorPageTutrioal\Pages\Employees\Details.cshtml**: This Razor Page displays detailed information for a specific employee, identified by an `id` in the URL. It shows the employee's name, department, email, and photo. A temporary message can also be displayed if set. The page includes navigation to go back to the index.
*   **RezorPageTutrioal\Pages\Employees\Details.cshtml.cs**: This C# Razor Pages code defines a `DetailsModel` for displaying employee information. It retrieves an `Employee` object using an injected `IEmployeeRepository` based on an ID passed via the URL. If the employee is not found, it redirects to a "NotFound" page. It also supports an optional `Message` parameter for displaying messages.
*   **RezorPageTutrioal\Pages\Employees\Edit.cshtml**: This Razor Page handles editing employee details. It allows users to update both core employee information and their notification preferences. The page dynamically displays "Edit" or "Create" based on whether an existing employee ID is provided. It also handles image uploads for employee photos.
*   **RezorPageTutrioal\Pages\Employees\Edit.cshtml.cs**: This `Edit.cshtml.cs` code handles the editing of employee records in a Razor Pages application. It allows users to view and modify existing employee details, or create new ones. The code supports uploading a new employee photo, validates the input, and utilizes dependency injection for data persistence and web hosting environment access.
*   **RezorPageTutrioal\Pages\Employees\Index.cshtml**: This Razor Page displays a list of employees. Each employee is presented in a card format, showing their name and photo. The page provides buttons to view, edit, or delete each employee's details. It dynamically loads employee images, defaulting to "noimage.jpg" if a photo is not available.
*   **RezorPageTutrioal\Pages\Employees\Index.cshtml.cs**: This C# code defines a Razor Page model for displaying a list of employees. It injects an `IEmployeeRepository` to fetch employee data. The `OnGet` method is triggered when the page is requested, populating the `Employees` property with all records from the repository for display.
*   **RezorPageTutrioal\Pages\Shared\_DisplayEmployeePartial.cshtml**: This Razor Page partial displays a single employee's information within a card component. It conditionally renders action buttons (View, Edit, Delete) based on the `ShowButtons` ViewData value. The employee's photo is displayed, defaulting to "noimage.jpg" if none is provided.
*   **RezorPageTutrioal\Pages\Shared\_Layout.cshtml**: This Razor Page layout (`_Layout.cshtml`) defines the common structure for the RezorPageTutrioal application. It includes essential HTML elements, viewport settings, and links to Bootstrap and custom CSS for styling. The header features a navigation bar with a brand link and toggler button, forming the base for all pages.
*   **RezorPageTutrioal\Pages\Shared\_ValidationScriptsPartial.cshtml**: This Razor Page partial view loads essential JavaScript files for client-side form validation. It includes jQuery Validate and jQuery Validate Unobtrusive, enabling dynamic validation of form inputs without requiring a full page reload. This enhances user experience by providing immediate feedback on input errors.
*   **RezorPageTutrioal\Pages\Shared\Components\HeadCount\Default.cshtml**: This Razor Page component displays a summary of employee headcounts by department. It iterates through `Model.DeptHeadCounts` to populate a table with department names and their corresponding employee counts. This is a view-only component for presenting aggregated data.
*   **RezorPageTutrioal\Pages\Shared\Components\HeadCount\Default.cshtml.cs**: This C# code defines a Razor Page component named `DefaultModel` for displaying department headcounts. It holds a list of `DeptHeadCount` objects, each containing a department name and its employee count. The `OnGet` method populates this list with sample data, intended to be replaced by actual data retrieval in a real application.
*   **RezorPageTutrioal\Pages\V2\Create.cshtml**: This Razor Page (`Create.cshtml`) is designed for creating new employee records. It renders an HTML form with fields for employee name, email, and photo path. The form utilizes ASP.NET Core Tag Helpers for data binding and validation, ensuring that required fields like 'Name' are marked and validated. Upon submission, the data is processed by the associated `CreateModel` behind the scenes.
*   **RezorPageTutrioal\Pages\V2\Create.cshtml.cs**: This C# code defines a Razor Pages model for creating a new Employee record. It handles GET requests to display the creation form and POST requests to submit new employee data. Upon successful validation and saving to the database via `AppDbContext`, it redirects to the Index page.
*   **RezorPageTutrioal\Pages\V2\Delete.cshtml**: This Razor Page facilitates the deletion of an employee record. It displays the employee's details for confirmation before proceeding. The page presents a form with a confirmation question and a hidden input, likely to submit the employee's ID for deletion via a POST request.
*   **RezorPageTutrioal\Pages\V2\Delete.cshtml.cs**: This Razor Pages code handles the deletion of an `Employee` record. The `OnGetAsync` method retrieves the employee to be deleted for confirmation, while `OnPostAsync` actually removes the employee from the database and redirects to the index page. It includes checks for null IDs and non-existent employees to ensure robust operation.
*   **RezorPageTutrioal\Pages\V2\Details.cshtml**: This Razor Page displays detailed information about a specific employee, including their name, email, photo path, and department. It utilizes the `Employee` model to bind and render the data. The page also provides links to edit the employee's details and navigate back to a list (implied by the incomplete `<a>` tag).
*   **RezorPageTutrioal\Pages\V2\Details.cshtml.cs**: This C# code defines a Razor Pages model (`DetailsModel`) for displaying the details of an `Employee`. It uses dependency injection to access an `AppDbContext` for data retrieval. The `OnGetAsync` method handles HTTP GET requests, fetching a specific employee by ID from the database. If the employee is not found, it returns a 404 Not Found result; otherwise, it populates the `Employee` property for display.
*   **RezorPageTutrioal\Pages\V2\Edit.cshtml**: This Razor Page enables users to edit an existing employee record. It presents a form with fields for the employee's name, email, and photo path. The page includes validation to ensure required fields are filled and that data formats are correct before submitting changes. A hidden input field preserves the employee's ID for the update operation.
*   **RezorPageTutrioal\Pages\V2\Edit.cshtml.cs**: This Razor Pages code handles editing an `Employee` record. The `OnGetAsync` method retrieves an employee by ID for display, while `OnPostAsync` updates the employee in the database after validation. It uses Entity Framework Core for data access and includes protection against overposting attacks.
*   **RezorPageTutrioal\Pages\V2\Index.cshtml**: This Razor Page displays a list of employees. It shows their Name, Email, PhotoPath, and Department. Users can navigate to create a new employee record or edit existing ones via links. The table is dynamically populated from the `Model.Employee` collection.
*   **RezorPageTutrioal\Pages\V2\Index.cshtml.cs**: This C# code defines the `IndexModel` for a Razor Page. It's responsible for fetching a list of `Employee` records from a database using an `AppDbContext`. The `OnGetAsync` method retrieves all employees asynchronously and makes them available to the Razor Page for display. This model serves as the backend logic for displaying employee data.
*   **RezorPageTutrioal\View Components\HeadCountViewComponent.cs**: This `HeadCountViewComponent` is a Razor View Component designed to display employee counts per department. It injects an `IEmployeeRepository` to fetch this data. The `Invoke` method retrieves the department employee counts and passes them to its associated view for rendering. This component promotes reusability for displaying departmental headcount across different pages.

## Git URL

https://github.com/tauhidhasan811/Employee-Manage
