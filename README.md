User Login Functionality – BDD Automation Suite

📌 Overview
This project demonstrates a Behavior-Driven Development (BDD) approach to testing user login functionality using Cucumber, Java, and Selenium WebDriver. It includes both valid and invalid login scenarios written in Gherkin syntax for clarity and maintainability.

🧪 Features
- ✅ Successful Login with valid credentials
- ❌ Error Handling for invalid credentials using Scenario Outline
- 📋 Parameterized Testing with Examples table
- 🔄 Reusable Step Definitions for cleaner code
- 🌐 Cross-browser Automation support
  
🛠️ Tech Stack
- Java
- Selenium WebDriver
- Cucumber (Gherkin)
- TestNG
- Maven
  
📂 Project Structure
src/

├── test/

│   ├── java/

│   │   └── stepDefinitions/

│   ├── resources/

│   │   └── features/

│       └── Login.feature



📄 Sample Gherkin Scenario

@ValidCredentials

Scenario: Successful Login with Valid Credentials

  Given User is on login page
  When User enters "kajal" and "kajal123"
  And Clicks on the Login button
  Then User should be redirected to the dashboard


🚀 How to Run
- Clone the repo
- Run mvn clean install
- Execute tests via TestNG or Cucumber runner
- View reports in /target/cucumber-reports


📌 Outcome
This project showcases my ability to:
- Build maintainable BDD test suites
- Automate real-world login workflows
- Apply parameterized testing and reusable components
- Prepare for SDET roles with hands-on frameworks

