# 🎓 ClubConnectFX

A desktop platform for managing **university clubs and events**, built with **Java 17, JavaFX and MySQL**. Students discover clubs, request to join and register for events, club admins run their clubs, and system admins oversee the whole platform.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-17-007396)
![MySQL](https://img.shields.io/badge/MySQL-JDBC-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/build-Maven-C71A36?logo=apachemaven&logoColor=white)

## 👥 Roles & features

**Student**
- Register / log in, manage profile
- Browse clubs and send join requests
- Browse and search events (by name or venue) and register for them
- Automatic **waitlist** — a waitlisted student is promoted when a seat opens
- Notifications dashboard

**Club admin**
- Manage club info
- Create and delete events
- Approve or reject pending join requests

**System admin**
- Manage clubs, admins, students and users
- Approve club requests
- Broadcast announcements to users
- System-wide dashboard

## 🏗️ Architecture
Layered design with clear separation of concerns:

```
src/main/java/
├── app/clubconnectfx/   JavaFX controllers + navigation/session
├── BL/                  Business logic (Auth, Club, Event, Student, admins)
├── dao/                 JDBC data access objects
└── model/               Domain classes (User, Student, Club, Event, Notification…)
src/main/resources/      FXML views + CSS
```

## 🛠️ Getting Started

**Requirements:** JDK 17+, Maven (or the included `mvnw`), MySQL 8+

1. Create a MySQL database named `club_connect1` and its tables.
2. Set your connection details in `src/main/java/dao/DBConnection.java`.
3. Run:

```bash
./mvnw clean javafx:run
```

## 🧰 Tech stack
Java · JavaFX · FXML/CSS · MySQL · JDBC · Maven · ControlsFX

## 👤 Author
**Shahzaib Khan** — Computer Science student · [GitHub](https://github.com/M-shahzaib-khan)
