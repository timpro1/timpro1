![Timur Myalo — Java Backend Development](./timur-myalo.png)

**Open to Java backend internships** · Astana, Kazakhstan · [Connect on LinkedIn](https://www.linkedin.com/in/timur-myalo-72b803459/)

I’m studying Java at Runtime after earning a bachelor’s degree in Radio Engineering and Electronics. I enjoy figuring out how data structures affect the way an application behaves.

## Tech stack

![Java](https://img.shields.io/badge/Java-C45116?style=flat-square&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-155C99?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Git](https://img.shields.io/badge/Git-C94224?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-24292F?style=flat-square&logo=github&logoColor=white) ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-37304F?style=flat-square&logo=intellijidea&logoColor=white) ![DataGrip](https://img.shields.io/badge/DataGrip-096B68?style=flat-square&logo=datagrip&logoColor=white)

**Core skills** · Object-oriented programming, Java Collections, data structures and algorithms

## Featured projects

| Project | What it does | Key concepts |
| --- | --- | --- |
| [**TaskTracker2**](https://github.com/timpro1/TaskTracker2) | Tracks tasks, epics and subtasks while keeping viewing history free of duplicates. | Hash maps, doubly linked lists |
| [**LibraryManager**](https://github.com/timpro1/LibraryManager) | Models how librarians, students, administrators and suppliers interact. | OOP, lists and maps |
| [**StepTracker**](https://github.com/timpro1/StepTracker) | Calculates monthly step totals, distance, calories and the longest streak of days meeting a goal. | Arrays, iteration |

### Inside TaskTracker2

What happens if you open task A, then B, then A again? The history should show **B → A**. I use a hash map to find the previous entry for A and a doubly linked list to move it to the end without scanning the history.

[View the history implementation](https://github.com/timpro1/TaskTracker2/blob/main/src/InMemoryHistoryManager.java) · [Explore the console demo](https://github.com/timpro1/TaskTracker2/blob/main/src/Main.java)

### Database practice

In a PostgreSQL marketplace schema, I used a unique constraint on each product and warehouse pair to prevent duplicate inventory records. Check constraints keep reserved quantities between zero and the total stock.
