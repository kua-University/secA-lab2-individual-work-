# Introduction to Software Engineering and Computing Lab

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
