Welcome to the JUST-MANAGER._. wiki!
# ROAD MAP

> **Purpose:** Build JUST-MANAGER while learning C++ from fundamentals to OOP and eventually transitioning these programming concepts into web development ;>

---

# Overall Roadmap

| Level | Focus | Main Goal | Status |
|---|---|---|---|
| Level 1 | Course Basics | Create and display course data | ✅ Completed |
| Level 2 | Dashboard & Menu | Build program navigation | ✅ Completed |
| Level 3 | Multiple Courses | Manage multiple course objects | 🔄 In Progress |
| Level 4 | CRUD | Add, View, Edit, Archive, Search | ⏳ Planned |
| Level 5 | Code Organization | Functions + better structure | ⏳ Planned |
| Level 6 | Course Intelligence | Calculations & course analysis | ⏳ Planned |
| Level 7 | Data Persistence | Save & load courses | ⏳ Planned |
| Level 8 | OOP | Convert project into classes | ⏳ Planned |
| Level 9 | Web Transition | Connect C++ concepts to web development | ⏳ Planned |

---

# Level 1) Course Basics

## Goal

Build the first version of JUST-MANAGER that can receive and display information about a course.

## Concepts to learn

- `Variables`
- `string`
- `double`
- `cin`
- `cout`
- `getline()`

## What I built

The program can receive information such as:

- Course name
- Course code
- Platform
- Instructor
- Status
- Start date
- End date
- Expected score

After receiving the information, the program displays it back to the user.

## How it works

```text
User
 ↓
Enter course information
 ↓
Store information in variables
 ↓
Display course information
```

## What this level means

At this point, JUST-MANAGER only works with **one course**.

The main thing I learned here was the basic C++ flow:

> **Input → Store → Output**

## Completed

- [x] Receive course information
- [x] Store course information
- [x] Display course information

## Next

Move from managing **one course** to building a program that can perform different actions.

---

# Level 2) Dashboard & Menu

## Goal

Turn the basic program into an interactive application where the user can choose what they want to do.

## Planned features

```text
1) View course
2) Edit course
3) Add course
4) Archive course
5) Exit
```

## Concepts to learn

- `if / else`
- `while`
- Menu control flow
- Input validation
- `cin.fail()`
- `cin.clear()`
- `cin.ignore()`
- `continue`

## What I built

The program now has a menu that continuously asks the user what they want to do.

The menu remains active until the user chooses **Exit**.

## Invalid input

If the user enters something that isn't a valid menu choice, the program displays:

```text
Invalid choice
```

and returns to the menu.

## Important concept

The menu is **not part of the Course data**.

```text
Course
→ stores information

Menu
→ controls what the program does
```

This helped separate **data** from **program control flow**.

## Completed

- [x] Create menu
- [x] Receive menu choice
- [x] Keep menu running with `while`
- [x] Handle invalid input
- [x] Exit option

## Next

The program currently has a menu, but it still needs to properly manage **multiple courses**.

---

# Level 3) Multiple Courses

## Goal

Change JUST-MANAGER from a program that handles one course into a program that can store and manage many courses.

## Concepts to learn

- `struct`
- `vector`
- `push_back()`
- `.size()`
- Index
- `for` loop

## Course structure

A `Course` represents **one course**.

```text
Course
├── course_name
├── course_code
├── platform
├── instructor
├── status
├── start_date
├── end_date
└── expected_score
```

## Course collection

Instead of having only one course, I created:

```cpp
vector<Course> courses;
```

This allows the program to store multiple `Course` objects.

## Add Course

When the user chooses **Add Course**:

```text
Enter course information
        ↓
Create Course object
        ↓
Add it to vector
        ↓
Course is stored
```

Each time I add a new course, the vector grows.

## View Course (**in progress**)

When the user chooses **View Course**, the program first checks whether there are any courses.

### No courses

```text
No course available
```

### Courses exist

The program uses a **`for` loop to iterate through the courses**.

Conceptually:

```text
i = 0 → courses[0]
i = 1 → courses[1]
i = 2 → courses[2]
...
```

`courses[i]` gives access to each individual course.

## Course Count

```cpp
courses.size()
```

tells me how many courses are currently stored.

Example:

```text
courses.size() = 2
```

means there are currently **2 courses**.

## What I have learned here

This is an important transition:

```text
One Course
     ↓
struct Course
     ↓
vector<Course>
     ↓
Multiple Courses
     ↓
for loop
     ↓
Access each course using index
```

## Completed

- [x] Create `Course` struct
- [x] Create `vector<Course>`
- [x] Add multiple courses
- [x] Count courses
- [x] Detect empty course list
- [x] View course list
- [x] Use `for` loop to iterate through courses

## Current state

**Level 3 is currently in progress.**

The next features to build are:

- [ ] Choose a specific course ✅9/9/26
- [ ] Edit a course ✅11/9/26
- [ ] Archive a course

After that, I can move into **CRUD**.

---

# Level 4) CRUD / Course Management

## Goal

Turn the current course list into a real management system.

## Features

**Create**
- Add Course

**Read**
- View Course
- View Course Details
- Search Course

**Update**
- Edit Course

**Delete / Archive**
- Archive Course

## Planned flow

```text
User selects feature
        ↓
Check whether courses exist
        ↓
Select a course
        ↓
Perform the operation
        ↓
Return to menu
```

## Concepts to learn

- Searching
- Index selection
- Updating vector elements
- Deleting elements
- Functions
- More input validation

## Next milestone

Complete all basic course-management operations.

---

# Level 5 — Code Organization

## Goal

The `main()` function is currently becoming large.

Instead of putting everything inside `main()`, I will learn how to separate features into functions.

For example:

```cpp
addCourse();
viewCourses();
editCourse();
archiveCourse();
searchCourse();
```

## Concepts

- Functions
- Parameters
- Return values
- Scope
- References
- `struct`
- Introduction to classes

## Goal

Move from:

```text
main()
 └── everything
```

to:

```text
main()
 ├── menu
 ├── addCourse()
 ├── viewCourses()
 ├── editCourse()
 └── archiveCourse()
```

---

# Level 6 — Course Intelligence

## Goal

Make JUST-MANAGER do more than simply store information.

The program should start **processing course data**.

## Planned features

- Course progress
- Course summary
- Expected score analysis
- Total courses
- Completed courses
- Courses in progress
- Deadline warnings

## Concepts

- Operators
- Conditions
- Loops
- Calculations
- Functions
- Data processing

---

# Level 7 — Save Data

## Goal

Currently, all courses disappear when the program closes.

I want JUST-MANAGER to remember them.

## Concepts

- `fstream`
- File input/output
- Writing data
- Reading data
- Data persistence

## Planned flow

```text
Start program
     ↓
Load saved courses
     ↓
Use program
     ↓
Add / Edit / Archive
     ↓
Save courses
     ↓
Close program
```

---

# Level 8 — OOP

## Goal

Rebuild the project using proper Object-Oriented Programming concepts.

## Planned structure

```text
Course
 ├── data
 └── course-related functions

CourseManager
 ├── add
 ├── view
 ├── edit
 ├── archive
 └── search
```

## Concepts

- Classes
- Objects
- Constructors
- `private`
- `public`
- Encapsulation
- Member functions

Inheritance and polymorphism will only be added if they actually make sense for the project.

---

# Level 9 — Web Transition

## Goal

Use everything learned from JUST-MANAGER as a foundation for web development.

## Concepts I can carry over

| C++ | Web |
|---|---|
| Variables | Data |
| Struct / Class | Models / Objects |
| Vector | Collections |
| Functions | Backend logic |
| Conditions | Business logic |
| CRUD | CRUD APIs |
| Validation | Form/API validation |
| File storage | Database |
| OOP | Backend architecture |

The goal isn't to turn this C++ project directly into a website.

The goal is to understand that the **programming concepts I learn here are transferable**.

---

# Progress Tracker

| Level | Status | Current Goal |
|---|---|---|
| 1 | ✅ Done | Course Basics |
| 2 | ✅ Done | Menu & Control Flow |
| 3 | 🔄 Current | Multiple Courses |
| 4 | ⏳ Next | CRUD |
| 5 | ⏳ | Functions & Organization |
| 6 | ⏳ | Course Intelligence |
| 7 | ⏳ | Save Data |
| 8 | ⏳ | OOP |
| 9 | ⏳ | Web Transition |

---

# What I Can Do Now

> At the beginning, I could only input and display information for one course.
>
> Now I can represent a course using a `struct`, store multiple courses using `vector`, add courses dynamically, count the number of courses, iterate through them using a `for` loop, display them, and handle invalid input.
>
> The project is still simple, but I am gradually turning it into a real course management system while learning C++.

---

# How I Will Update This Wiki

Whenever I finish a feature, I will update three things in the relevant level:

### 1. What I built
What feature I just completed.

### 2. What I learned
What C++ concepts I learned or practiced while building it.

### 3. Next
What I should build or learn next.

This makes the Wiki both a **project documentation** and a **personal learning roadmap**.

The GitHub commit history records **what changed in the code**, while this Wiki records **what the change means, what I learned from it, and what I plan to do next**.

---

# Development Philosophy

JUST-MANAGER is being developed step by step.

I am not trying to build the complete application immediately. Each level introduces new programming concepts and turns those concepts into an actual feature of the project.

The goal is to make the project grow together with my C++ knowledge:

```text
Learn a concept
      ↓
Understand the concept
      ↓
Apply it to JUST-MANAGER
      ↓
Commit the change
      ↓
Document the milestone
      ↓
Plan the next feature
```

This allows the project to serve as both a **C++ learning project** and a record of my programming progress.
