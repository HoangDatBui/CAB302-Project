# CRAM IT! 🎓

**CRAM IT!** is a comprehensive flashcard learning application built with JavaFX that helps students and learners study effectively through interactive flashcard decks with multiple study modes and performance tracking.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Testing](#testing)
- [Contributing](#contributing)

## Overview

CRAM IT! is a feature-rich flashcard application designed to enhance the learning experience through:
- **Organized Study Materials**: Create and manage flashcard decks organized by topic
- **Adaptive Learning**: Smart study mode that prioritizes cards based on your performance
- **Progress Tracking**: Comprehensive session analytics and performance metrics
- **Data Portability**: Import and export decks via CSV for easy sharing and backup

## Features

### User Management
- Secure registration and authentication with email validation
- Password encryption using SHA-256 hashing
- Account recovery through security questions
- Profile management (update email, password, security questions)

### Deck Management
- Create, edit, and delete flashcard decks
- Bookmark frequently used decks for quick access
- Import/export decks in CSV format
- Soft delete with recycle bin recovery

### Flashcard System
- Create cards with questions, answers, and optional tags
- Edit existing cards within decks
- Tag-based organization for better categorization
- Recycle bin for recovering deleted cards

### Study Modes
- **Sequential Mode**: Study cards in their original order
- **Random Mode**: Shuffled presentation for varied practice
- **Smart Mode**: Adaptive learning that focuses on cards you find challenging

### Analytics & Tracking
- Session recording with start/end timestamps
- Performance metrics (correct/incorrect answers)
- Time tracking per card
- Historical data for progress monitoring
- Comprehensive results view after each session

## Technology Stack

- **Language**: Java 21 (Amazon Corretto)
- **UI Framework**: JavaFX 21.0.1
- **Database**: SQLite 3.36.0
- **Build Tool**: Apache Maven
- **Testing**: JUnit Jupiter 5.10.2
- **Logging**: Apache Log4j2 2.20.0
- **Additional Libraries**: ControlsFX, FormsFX, BootstrapFX, TilesFX

## Prerequisites

Ensure you have the following installed:

- [Java 21 (Amazon Corretto)](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/downloads-list.html)
- [Git](https://git-scm.com/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/) (recommended)
- [Maven](https://maven.apache.org/download.cgi) (optional - Maven wrapper included)
  - For Windows users: [Maven Installation Guide](https://www.youtube.com/watch?v=Xatr8AZLOsE)

Additionally, if you're part of the development team, ensure you have access to the project's Trello and Discord for collaboration.

## Installation

### Clone the Repository

Using HTTPS:
```bash
git clone https://github.com/apscandy/CAB302-Project.git
cd CAB302-Project
```

Using SSH:
```bash
git clone git@github.com:apscandy/CAB302-Project.git
cd CAB302-Project
```

### Import into IntelliJ IDEA

1. Open IntelliJ IDEA
2. Select **File > Open**
3. Navigate to the cloned project folder and select it
4. IntelliJ will automatically detect the Maven project and import dependencies

## Running the Application

### Option 1: IntelliJ IDEA

1. Open the project in IntelliJ IDEA
2. Locate the `HelloApplication.java` file in the project explorer
3. Right-click and select **Run 'HelloApplication'**
4. The application window will launch

### Option 2: Maven Command Line

First, validate the Maven project:
```bash
./mvnw validate
```

Run the application:
```bash
./mvnw javafx:run
```

### Option 3: System Maven (if installed)

```bash
mvn validate
mvn javafx:run
```

For more Maven commands, see the [Maven in 5 Minutes Guide](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html).

## Project Structure

```
CAB302-Project/
├── src/
│   ├── main/
│   │   ├── java/com/cab302/cab302project/
│   │   │   ├── controller/        # JavaFX controllers
│   │   │   │   ├── card/          # Card management
│   │   │   │   ├── deck/          # Deck management
│   │   │   │   ├── testMode/      # Study mode controllers
│   │   │   │   ├── results/       # Session results
│   │   │   │   ├── recyclebin/    # Recycle bin functionality
│   │   │   │   └── user/          # User management
│   │   │   ├── model/             # Data models and DAOs
│   │   │   │   ├── card/          # Card entity and DAO
│   │   │   │   ├── deck/          # Deck entity and DAO
│   │   │   │   ├── session/       # Session tracking
│   │   │   │   ├── user/          # User entity and DAO
│   │   │   │   └── userSecQuestions/
│   │   │   ├── util/              # Utility classes
│   │   │   ├── error/             # Custom exceptions
│   │   │   ├── ApplicationState.java
│   │   │   └── HelloApplication.java
│   │   └── resources/             # FXML views, CSS, assets
│   └── test/java/                 # JUnit tests
├── docs/                          # Documentation
├── pom.xml                        # Maven configuration
└── README.md
```

## Database Schema

CRAM IT! uses SQLite with the following tables:

### Core Tables

**user**
- Stores user account information
- Encrypted passwords with SHA-256
- Unique email constraint

**deck**
- Collections of flashcards
- Supports bookmarking and soft delete
- Foreign key to user (CASCADE delete)

**card**
- Individual flashcards with question/answer/tags
- Soft delete support
- Foreign key to deck (CASCADE delete)

**user_security_question**
- Three security questions per user for account recovery

### Session Tracking

**session**
- Records study session metadata
- Tracks session type (Sequential, Random, Smart)
- Start/end timestamps

**session_results**
- Performance data per card per session
- Correct/incorrect counts
- Time-to-answer metrics

### Logging

**events**
- Application event logging
- User activity tracking

## Testing

The project includes comprehensive unit tests using JUnit 5.

### Run All Tests

Using Maven wrapper:
```bash
./mvnw test
```

Using system Maven:
```bash
mvn test
```

### Run Tests in IntelliJ

1. Right-click on the `src/test/java` folder
2. Select **Run 'All Tests'**

### Test Coverage

Tests are organized to match the source structure:
- Model tests (DAOs and entities)
- Controller tests
- Utility class tests

## Contributing

We welcome contributions! Please follow these guidelines:

1. Read the [CONTRIBUTING.md](./CONTRIBUTING.md) file for detailed guidelines
2. Create a feature branch from `dev`
3. Follow the existing code style and conventions
4. Write tests for new functionality
5. Update documentation as needed
6. Submit a pull request to the `dev` branch

### Contributors

See [CONTRIBUTORS.md](./CONTRIBUTORS.md) for a list of all contributors to this project.

## License

This is a university project for CAB302. Please check with the project maintainers regarding licensing.

---

**Project**: CAB302 Software Development Project
**Version**: 1.0-SNAPSHOT
**Java Version**: 21
