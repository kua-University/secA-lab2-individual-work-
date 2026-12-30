Introduction to Software Engineering and Computing Lab

Student Name: Alexander Tesfaye Ayele
Course: Introduction to Software Engineering and Computing
Work Type: Individual Lab Work

1. Version Control Systems (Git and GitHub)

Objective

To understand Git and GitHub, create repositories, track changes, and practice collaboration using branches and pull requests.

Activities Completed

- Configured Git username and email.
- Created a local Git repository.
- Created a README file, staged changes, and committed them.
- Created a GitHub repository and connected it to the local repository.
- Pushed changes to GitHub.
- Practiced branches, pull requests, merging, and pulling updates.
- Studied merge conflict identification and resolution.

Important Git Commands

git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git init
git status
git add .
git commit -m "Initial commit"
git remote add origin REPOSITORY_URL
git push -u origin main
git checkout -b feature-branch
git push origin feature-branch
git pull origin main
git merge feature-branch

2. Software Engineering Tools and SDLC

2.1 SDLC Overview

The Software Development Life Cycle (SDLC) describes the main stages of developing software:

1. Planning
2. Requirements Analysis
3. System Design
4. Implementation
5. Testing
6. Deployment
7. Maintenance

Sample Project: Library Management System

Purpose: To help a library manage books and member activities.

Main Requirements:

- Members can search for books.
- Members can borrow and return books.
- Librarians can add books.
- The system keeps track of available books.

2.2 UML Diagrams

Use Case Diagram – Library Management System

Actors: Librarian and Member.
Use cases: Borrow Book, Return Book, Search Catalog, and Add Book.

"Use Case Diagram" (01_Library_Use_Case_Diagram.png)

Class Diagram – To-Do List Application

Classes: User and Task.

- User: id, name, email; addTask(), removeTask().
- Task: id, description, isCompleted; markComplete().

"Class Diagram" (02_Todo_List_Class_Diagram.png)

Activity Diagram – User Login Process

The diagram shows entering credentials, validating them, and either accessing the dashboard or displaying an error.

"Activity Diagram" (03_User_Login_Activity_Diagram.png)

2.3 Code Editors and Linters

Code editors studied:

- Visual Studio Code
- Sublime Text

Important features: syntax highlighting, auto-completion, and extensions for debugging, linting, and version control.

Examples of linters:

- ESLint – JavaScript
- Pylint – Python
- Checkstyle – Java

2.4 ESLint Exercise

Installation:

npm install eslint --save-dev

Initialization:

npx eslint --init

Example of poorly written code:

function sayhello(name){
console.log("hello"+ name)
}

Improved code:

function sayHello(name) {
    console.log("Hello, " + name);
}

Run ESLint:

npx eslint yourfile.js --fix

"Code Editors and Linters" (04_Code_Editors_and_Linters.png)

3. Introduction to Agile Methodology

3.1 Agile Principles and Frameworks

Agile emphasizes:

- Individuals and interactions.
- Working software.
- Customer collaboration.
- Responding to change.

Frameworks studied: Scrum, Kanban, and SAFe.

Scrum Roles: Product Owner, Scrum Master, and Development Team.

Scrum Events: Sprint Planning, Daily Stand-up, Sprint Review, and Sprint Retrospective.

3.2 Mock Agile Sprint

Project: Simple E-commerce Website

Main features:

- User registration and login.
- Product listing and search.
- Shopping cart.
- Order placement and confirmation.

3.3 User Stories

1. As a customer, I want to create an account so that I can save my preferences.
2. As a customer, I want to log in so that I can access my account.
3. As a customer, I want to view products so that I can choose what to buy.
4. As a customer, I want to search for products so that I can find items quickly.
5. As a customer, I want to view product details so that I can make informed decisions.
6. As a customer, I want to add items to my cart so that I can review my purchases.
7. As a customer, I want to place an order and receive confirmation so that I know my purchase was successful.

3.4 Sprint Planning

User stories were prioritized, divided into smaller tasks, estimated, and organized for the Sprint.

Example Tasks:

- Design registration page.
- Create login page.
- Prepare product listing.
- Add product search.
- Design product details page.
- Implement shopping cart.
- Prepare order confirmation page.

3.5 Trello Board

Board Name: E-commerce Agile Sprint
Board Link: https://trello.com/b/1vNC1UeI/e-commerce-agile-sprint

The board contains four lists:

- Backlog
- To Do
- In Progress
- Done

Tasks are represented as cards and moved between lists to track progress.

"Agile Sprint Board" (05_Agile_Sprint_Board_Example.png)

3.6 Sprint Review and Challenges

The Sprint Review presents the prioritized user stories, task breakdown, and Trello board.

Challenges Faced During Sprint Planning:

- Prioritizing the most important user stories.
- Estimating the time required for each task.
- Dividing responsibilities and organizing tasks.
- Understanding how to track tasks using Trello.

3.7 Sprint Retrospective

What Went Well?

- User stories helped organize requirements.
- Tasks were divided into smaller activities.
- Trello helped visualize the work.

What Could Be Improved?

- Improve time estimation.
- Communicate responsibilities more clearly.
- Update the task board regularly.

Action Items:

- Improve teamwork and communication.
- Plan tasks more carefully.
- Track progress regularly.

Conclusion

This individual lab work helped me understand Git and GitHub, software engineering tools, UML diagrams, SDLC, code quality tools, and Agile project planning. It also helped me practice organizing software development tasks and tracking progress using Trello.

References

- S.E.C Lab and Manuals.
- Git Documentation: https://git-scm.com/doc
- GitHub Documentation: https://docs.github.com/
- ESLint Documentation: https://eslint.org/
- Agile Manifesto: https://agilemanifesto.org/
- Trello: https://trello.com/