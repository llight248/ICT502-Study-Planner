# ICT502 – Study Planner and Task Management Application

## Project Overview

The Study Planner and Task Management Application is a Python-based application designed to help university students organise and manage their study tasks.

The application allows users to create tasks, set deadlines and priorities, manage task statuses, and organise tasks into hierarchical subtasks.

It also provides recursive progress calculation to help users monitor their overall study progress.

The application is developed using Python and provides an interactive interface through Google Colab.

## 2. Main Features

### Task Management
- Create new tasks and subtasks.
- Edit existing task information.
- Delete tasks and their associated subtasks.
- Assign subjects, due dates and priorities.
- Update task statuses.

### Task Organisation
- Organise tasks using parent-child relationships.
- Display tasks in a hierarchical tree structure.
- Search tasks by title or subject.
- Filter tasks by status, priority or subject.
- Sort tasks by due date.

### Progress Tracking
- Calculate individual task progress based on status.
- Calculate parent task progress using recursive algorithms.
- Display overall progress as a percentage.

### Database Management
- Store task information using SQLite.
- Automatically create the database table if it does not exist.
- Retrieve, update and delete stored task records.

## Installation and Setup

### Requirements

- Python 3.x
- Google Colab or a compatible Jupyter Notebook environment.
- ipywidgets

Google Colab is the recommended environment for running this project.

### Running the Application

1. Open Google Colab.
2. Upload `ICT502_Study_Planner_Final.ipynb`.
3. Open the uploaded notebook.
4. Select **Runtime → Run all**.
5. Wait for all cells to execute.
6. The Study Planner interface will appear at the bottom of the notebook.

No manual database creation is required. The application automatically creates the SQLite database and tasks table during initialisation.

**Note:** When running in a local Jupyter environment, update `DATABASE_PATH` to a writable database location and ensure that ipywidgets is installed.

## How to Use the Application

The application provides three main tabs.

### Add Task
- Enter a task title and subject.
- Select a due date and priority.
- Select a parent task to create a subtask.
- Click **Add Task** to save the task.

If no parent task is selected, a top-level task is created.

### Manage Tasks
- Select an existing task.
- Edit its title, subject, due date or priority.
- Change its status.
- Click **Save Changes** to update the task.
- Click **Show Progress** to calculate task progress.
- Click **Delete Task** to remove a task.

Deleting a parent task also deletes its associated subtasks.

### Search & View
- Search tasks by title or subject.
- Filter tasks by status.
- Filter tasks by priority.
- Filter tasks by subject.
- Sort tasks by due date.
- Display all tasks.
- Display the hierarchical task tree.

## Progress Calculation

The application uses a recursive algorithm to calculate task progress.

For tasks without subtasks, progress is determined by their status:

| Task Status | Progress |
|---|---:|
| Not Started | 0% |
| In Progress | 50% |
| Completed | 100% |

For parent tasks, progress is calculated as the average progress of their subtasks.

**Example:**

- Subtask 1: Completed (100%)
- Subtask 2: In Progress (50%)

Parent task progress:

`(100 + 50) / 2 = 75%`

The recursive function also supports nested subtasks.

## Author

**Project:** ICT502 Assessment 3 – Individual Programming Project

**Application:** Study Planner and Task Management Application

**Programming Language:** Python

**Execution Environment:** Google Colab
