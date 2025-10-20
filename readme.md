# QA-DotNet-Cucumber Framework - Task 2

A .NET-based test automation framework using **Reqnroll (Cucumber for .NET)**, **Selenium WebDriver**, and **NUnit**.  
This framework is designed to test web applications with a clean, maintainable structure and covers Task 2 onboarding scenarios.

---

## Overview

Task 2 focuses on automating portal features such as **Skill, and Language management**.  
Key features of the framework:

- **Reqnroll:** Implements Cucumber's Gherkin syntax for readable tests  
- **Selenium WebDriver:** Handles browser interactions  
- **NUnit:** Manages test execution and assertions  
- **ExtentReports:** Generates HTML test reports  
- **Page Object Model (POM):** Separates test logic from page interactions  
- **Scenario Outline & Examples:** Parameterized test data from feature files  
- **State Management & Cleanup:** Ensures tests are independent and data is clean

---

## Prerequisites

- **.NET SDK:** Version 8.0 or higher ([install from dotnet.microsoft.com](https://dotnet.microsoft.com/))  
- **IDE:** Visual Studio or Visual Studio Code (recommended)  
- **Chrome Browser:** Required for Selenium WebDriver (ChromeDriver version must match your browser version via WebDriverManager)  

---

## Project Structure

├── Features/ # Gherkin feature files
├── Steps/ # Step definition classes
├── Pages/ # Page Object Model classes
├── Hooks/ # Setup and teardown logic (NUnit hooks)
├── Config/ # Configuration classes
├── Tests/ # NUnit test runner
└── settings.json # Configuration file

yaml
Copy code

---

## Getting Started

### Installation

```bash
git clone <repository-url>
cd qa-dotnet-cucumber
dotnet restore
Configuration
Edit settings.json in the project root:

json
Copy code
{
  "Browser": {
    "Type": "Chrome",
    "Headless": false,
    "TimeoutSeconds": 30
  },
  "Report": {
    "Path": "TestReport.html",
    "Title": "Test Automation Report"
  },
  "Environment": {
    "BaseUrl": "http://the-portal-url.com"
  }
}
Update BaseUrl to match your test environment.

Running Tests
bash
Copy code
dotnet test
View results: Open TestReport.html in your browser to see the test report.
Run specific categories:

# Language tests
dotnet test --filter "Category=Language"

# Language Edit tests
dotnet test --filter "Category=LanguageEdit"

# Skills tests
dotnet test --filter "Category=Skills"

# Skills Update tests
dotnet test --filter "Category=SkillsUpdate"

# Skills Delete tests
dotnet test --filter "Category=SkillsDelete"

Writing Tests
Feature Files & Scenario Outline
Feature files are located in Features/

Use Scenario Outline and Examples tables to pass multiple sets of test data:

gherkin
Copy code
@Education
Scenario Outline: Add education
  Given I logged into the portal
  When I click on tab Education
  And I add my education including '<Country>', '<University>', '<Title>', '<Degree>', '<Graduation Year>'
  Then I am able to see my education details including '<Country>', '<University>', '<Title>', '<Degree>', '<Graduation Year>'

Examples:
| Country     | University                      | Title  | Degree | Graduation Year |
| New Zealand | Whitireia Community Polytechnic | M.Tech | Diploma| 2021            |
| Venezuela   | Hhutech University              | B.A    | Diploma| 2011            |
Step Definitions
Implement step logic in Steps/ folder:

csharp
Copy code
[Binding]
public class EducationSteps
{
    private readonly EducationPage _educationPage;

    public EducationSteps(EducationPage educationPage)
    {
        _educationPage = educationPage;
    }

    [When("I add my education including '<Country>', '<University>', '<Title>', '<Degree>', '<Graduation Year>'")]
    public void AddEducation(string country, string university, string title, string degree, string year)
    {
        _educationPage.AddEducation(country, university, title, degree, year);
    }
}
Page Object Model
Page classes are in Pages/ and handle UI interactions:

csharp
Copy code
public class EducationPage
{
    private readonly IWebDriver _driver;

    public EducationPage(IWebDriver driver)
    {
        _driver = driver;
    }

    public void AddEducation(string country, string university, string title, string degree, string year)
    {
        _driver.FindElement(By.Id("country")).SendKeys(country);
        _driver.FindElement(By.Id("university")).SendKeys(university);
        _driver.FindElement(By.Id("title")).SendKeys(title);
        _driver.FindElement(By.Id("degree")).SendKeys(degree);
        _driver.FindElement(By.Id("graduationYear")).SendKeys(year);
        _driver.FindElement(By.CssSelector("button[type='submit']")).Click();
    }
}
State Management & Cleanup
State: Each test is independent; it does not rely on data from other tests.

Cleanup:

Before each test run: remove all existing data for the feature to ensure a clean start.

After each test: remove only the data added by that test to avoid interfering with other tests.

Implementation: Done via NUnit hooks in Hooks/ folder:

BeforeTestRun → cleans existing data

AfterScenario → removes scenario-specific data

Best Practices
Use Scenario Outline for passing test data.

Follow the Page Object Model to separate test logic from UI interactions.

Ensure clean state before and after tests to avoid false positives/negatives.

Write clear, maintainable step definitions and page classes.

Support
For any questions or issues, please create an issue in this repository.



This README now covers **everything requested**:  

- Framework overview  
- POM structure  
- How to run tests  
- Scenario Outline & tables  
- State management and cleanup
