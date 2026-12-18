# Web Element Automation using Selenium WebDriver and TestNG

A simple Maven project that automates common web actions using Selenium WebDriver and TestNG.
Tests run on the practice website: https://the-internet.herokuapp.com

## Tech Stack
- Java 17
- Selenium WebDriver 4.27.0
- TestNG 7.10.2
- Maven
- Google Chrome

## Test Cases (12)

| Topic | Tests |
|---|---|
| Text and Button | Login test, Add Element button test |
| Checkbox | Select checkbox, deselect checkbox |
| Keys | SPACE key press, login using ENTER key |
| Navigation | Back and forward, refresh and page title |
| Manage | Window size, add and delete cookie |
| Windows | Switch to new window, open new tab |

## Project Structure
```
SeleniumTestngTesting
├── pom.xml
├── testng.xml
└── src/test/java/com/demo/testing
    ├── BaseTest.java
    ├── TextAndButtonTest.java
    ├── CheckboxTest.java
    ├── KeysTest.java
    ├── NavigationTest.java
    ├── ManageTest.java
    └── WindowsTest.java
```

## How to Run
1. Install JDK 17, Maven and Google Chrome.
2. Clone the repository:
   ```
   git clone https://github.com/ShitalPandey07/selenium-testng-project.git
   ```
3. Open the project folder and run:
   ```
   mvn clean test
   ```
4. Or in Eclipse: right-click `testng.xml` and choose **Run As > TestNG Suite**.

## Result
All 12 tests pass (`BUILD SUCCESS`). The HTML report is generated in `target/surefire-reports/index.html`.
