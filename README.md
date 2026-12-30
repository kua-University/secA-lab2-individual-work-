# Introduction to Software Engineering and Computing Lab
###part1
## About This Repository
This repository contains my individual lab exercises
for the Introduction to Software Engineering and Computing course.

## Lab Sections
1. Version Control Systems – Git and GitHub
2. Software Engineering Tools and SDLC
3. Agile Methodology

## Objectives
- Understand version control using Git.
- Practice repository management and collaboration.
- Create basic UML diagrams.
- Understand code editors and linters.
- Practice Agile planning and user stories.

## Student Information
Name: Alexander Tesfaye Ayele

Course: Introduction to Software Engineering and Computing
## My Learning Progress
I am beginning my practical work with GitHub.
I will document my progress as I complete each lab section.

###part2
Code Editors and Linters

1. Introduction to Code Editors

A code editor is a software application used by programmers to write, edit, and manage source code. Modern code editors make programming easier, faster, and more organized.

Examples include Visual Studio Code (VS Code) and Sublime Text.

Important features of modern code editors:

- Syntax Highlighting: Displays different parts of code in different colors to make it easier to read.
- Auto-completion: Suggests code while the programmer is typing.
- Extensions: Adds extra features such as linting, debugging, and Git integration.
- Debugging: Helps programmers find and correct errors in their programs.

2. Setting Up Linters

A linter is a tool that analyzes source code to identify possible errors, bugs, and coding-style problems. Linters help programmers write cleaner and more consistent code.

Examples of linters:

Linter| Programming Language

ESLint| JavaScript
Pylint| Python
Checkstyle| Java

3. JavaScript Linter Example

The following example shows poorly formatted JavaScript code:

function sayhello(name){
console.log("hello"+ name)
}

Improved version:

function sayHello(name) {
    console.log("Hello, " + name);
}

The improved version uses a clearer function name, consistent indentation, proper spacing, and a semicolon.

4. ESLint Commands

The following commands are used to install and run ESLint in a JavaScript project:

npm install eslint --save-dev

Installs ESLint as a development dependency.

npx eslint --init

Starts the ESLint configuration process.

npx eslint yourfile.js --fix

Checks the specified JavaScript file and automatically fixes some problems that ESLint can safely correct.

Conclusion

Code editors and linters are important software development tools. Code editors help programmers write and manage code, while linters help identify problems and maintain coding standards. Using both tools improves code readability, consistency, and quality.

Practical note: The commands and code examples are prepared for this lab. ESLint installation and execution must still be tested on a computer.
Part 3: Introduction to Agile Methodology

1. Introduction to Agile

Agile is a software development approach that focuses on teamwork, customer feedback, continuous improvement, and delivering software in small steps.

Unlike traditional development methods, Agile allows teams to respond to changing requirements throughout a project.

Key Agile Principles

1. Individuals and interactions over processes and tools.
2. Working software over comprehensive documentation.
3. Customer collaboration over contract negotiation.
4. Responding to change over following a plan.

Common Agile Frameworks

- Scrum: Organizes work into short periods called Sprints.
- Kanban: Uses a visual board to track tasks.
- SAFe: Helps large organizations apply Agile practices across multiple teams.

Scrum Roles

- Product Owner: Defines product goals and prioritizes requirements.
- Scrum Master: Helps the team follow Scrum practices and removes obstacles.
- Development Team: Designs, builds, and tests the product.

Scrum Events

- Sprint Planning: The team decides what work to complete during a Sprint.
- Daily Scrum: A short meeting to discuss progress and obstacles.
- Sprint Review: The team presents completed work.
- Sprint Retrospective: The team discusses what went well and what should improve.

2. Mock Agile Sprint

2.1 Project Scenario

Project Name: Simple E-commerce Website

Project Goal: Develop a simple online shopping website where customers can create accounts, search for products, add products to a shopping cart, and place orders.

Main Features

1. User registration and login.
2. Product listing and search.
3. Shopping cart.
4. Order placement and confirmation.

2.2 User Stories

A user story is a short description of a feature from the user's point of view.

The common format is:

"As a [user], I want [goal], so that [benefit]."

Seven User Stories

1. As a customer, I want to create an account, so that I can use the online store.
2. As a customer, I want to log in, so that I can access my account.
3. As a customer, I want to view available products, so that I can choose what to buy.
4. As a customer, I want to search for products by name, so that I can find items quickly.
5. As a customer, I want to view product details, so that I can make informed decisions.
6. As a customer, I want to add products to my shopping cart, so that I can review my selections.
7. As a customer, I want to place an order, so that I can purchase the selected products.

2.3 Sprint Planning

Sprint Planning is the process of selecting and organizing tasks that the team plans to complete during a Sprint.

A. Backlog Prioritization

Priority| User Story
High| Create an account
High| Log in
High| View products
Medium| Search products
Medium| View product details
High| Add products to cart
High| Place an order

B. Task Breakdown and Time Estimation

Task| Estimated Time
Design registration page| 2 hours
Create login page| 2 hours
Prepare product listing| 3 hours
Add product search| 2 hours
Design product details page| 2 hours
Implement shopping cart layout| 3 hours
Prepare order confirmation page| 2 hours

These are planning estimates, not measured completion times.

C. Task Assignment

Task| Assigned Role
Registration page| Developer 1
Login page| Developer 2
Product listing| Developer 3
Product search| Developer 1
Product details| Developer 2
Shopping cart| Developer 3
Order confirmation| Developer 1 and Developer 2

The team should replace these role labels with the actual names of its members.

D. Trello Board Setup

The project board contains four columns:

1. Backlog: All identified tasks waiting to be selected.
2. To Do: Tasks selected for the current Sprint.
3. In Progress: Tasks currently being worked on.
4. Done: Tasks that have been completed and checked.

Task cards are moved from one column to another as the work progresses.

3. Sprint Review and Retrospective

3.1 Sprint Review

During the Sprint Review, the team presents its work and discusses progress.

The presentation includes:

- The project goal and main features.
- The seven user stories and their priorities.
- The task breakdown and estimated time.
- The Trello board showing the task status.
- Challenges encountered during planning.

3.2 Sprint Retrospective

The Sprint Retrospective helps the team improve its future work.

What went well?

- The team identified the main project requirements.
- User stories helped explain customer needs.
- Tasks were organized by priority.

What could be improved?

- Some tasks may need more accurate time estimates.
- Communication between team members could improve.
- Tasks should be reviewed regularly.

Action Items for the Next Sprint

1. Improve communication among team members.
2. Review task progress regularly.
3. Update priorities when requirements change.
4. Test completed features before marking them Done.

Conclusion


Agile helps software development teams organize their work, communicate effectively, and respond to changing requirements. Through this mock E-commerce Sprint, the team practiced writing user stories, prioritizing requirements, estimating tasks, assigning responsibilities, and tracking progress using a Kanban-style board.

Sprint Review

During the Sprint Review, the team checks the progress of the e-commerce website project.

- The team reviews completed tasks.
- The team demonstrates the completed features.
- The team collects feedback.
- The team identifies tasks that still need improvement.

Sprint Retrospective

The team discusses how to improve its work in the next Sprint.

What went well?

- Tasks were organized clearly.
- Team members understood their responsibilities.

What could be improved?

- Some tasks may take longer than expected.
- Communication between team members could improve.

Action items:

- Communicate regularly.
- Update the Trello board.
- Complete and test tasks before moving them to Done.

Conclusion

Agile methodology helps the team organize work, collaborate, receive feedback, and improve the e-commerce website step by step.

Trello Board

The team used Trello to organize and track the tasks of the e-commerce project.

Trello Board Link: [https://trello.com/b/1vNC1UeI/e-commerce-agile-sprint]
