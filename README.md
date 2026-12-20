# To-Do-List
JavaScript Interactive To-Do List Application
Project Overview

The To-Do List Application is an interactive web development project built using HTML5, CSS3, and JavaScript.

This application allows users to add, complete, undo, and delete daily tasks. It uses JavaScript DOM manipulation and event listeners to provide interactive functionality and LocalStorage to save tasks in the browser.

The main objective is to understand JavaScript events, application state handling, and browser storage.

Project Objectives
Understand DOM manipulation using JavaScript.
Learn JavaScript event listeners.
Handle click and Enter key events.
Dynamically add and remove HTML elements.
Manage application state using arrays and objects.
Store and retrieve data using LocalStorage.
Build an interactive web application.
Technologies Used
HTML5 – Application structure.
CSS3 – Styling and responsive design.
JavaScript – Application functionality.
DOM API – Dynamic HTML manipulation.
LocalStorage – Browser data persistence.
Project Structure
text
todo-list/
│
├── index.html
├── style.css
├── script.js
└── README.md

Key Features
Add new tasks.
Mark tasks as completed.
Undo completed tasks.
Delete individual tasks.
Add tasks using the Enter key.
Automatically save tasks in LocalStorage.
Restore saved tasks after refreshing the page.
Display total and completed task counts.
Responsive user interface.
JavaScript Concepts Implemented
1. DOM Manipulation

Used JavaScript DOM methods to dynamically create, update, and remove HTML elements.

Methods include:

document.getElementById()
document.createElement()
appendChild()
classList.add()
innerHTML
2. Event Listeners

Implemented event listeners to handle user interactions.

Click Event: Adds, completes, and deletes tasks.
Keyboard Event: Adds tasks when the Enter key is pressed.
3. LocalStorage

Used browser LocalStorage to persist task data.

Methods include:

localStorage.setItem()
localStorage.getItem()
JSON.stringify()
JSON.parse()
4. State Management

Used JavaScript arrays and objects to manage task information, including task names and completion status.

Installation and Setup

Follow these steps to run the project locally.

Step 1: Clone the repository

bash
git clone https://github.com/your-username/todo-list.git


Step 2: Navigate to the project folder

bash
cd todo-list


Step 3: Open the project

Open the folder in Visual Studio Code.

Step 4: Run the application

Open index.html in your browser or use the Live Server extension.

How to Use
Enter a task in the input field.
Click the Add Task button or press Enter.
Click Complete to mark a task as finished.
Click Undo to restore a completed task.
Click Delete to remove a task.
Refresh the browser to verify that your tasks are saved.
Testing
Test Case	Expected Result
Add a task	Task appears in the list
Press Enter	Task gets added
Complete a task	Task is marked completed
Undo a task	Task becomes active
Delete a task	Task is removed
Refresh the page	Saved tasks remain available
Submit empty input	Validation message appears
Learning Outcomes

After completing this project, I gained practical knowledge of:

JavaScript fundamentals.
DOM manipulation.
Click and keyboard event handling.
JavaScript arrays and objects.
Application state management.
Browser LocalStorage.
JSON data conversion.
Building interactive web applications.
Future Improvements
Add task editing functionality.
Add task categories.
Add due dates and reminders.
Implement search functionality.
Add task filters (All, Active, Completed).
Implement dark mode.
Add a clear-all-tasks option.
Live Demo

Website: https://github.com/konetileelasri-blip/To-Do-List

Author

Name:k.leelasri

GitHub: https://github.com/konetileelasri-blip

LinkedIn: https://www.linkedin.com/in/koneti-leelasri-61b3343a0?utm_source=share_via&utm_content=profile&utm_medium=member_android

License

This project is developed for educational and learning purposes.

⭐ If you find this project useful, feel free to star the repository!
