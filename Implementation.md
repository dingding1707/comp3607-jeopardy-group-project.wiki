## Environment Setup

This project is a Java Swing application built using Maven.

## Prerequisites

- Java JDK 11 or higher
- Maven 3.8+
- Verify:
- * java -version
- * mvn  -version

### Recommended IDE:

- VS Code with Java + Maven extensions

## Cloning the Repository
- git clone https://github.com/<org-or-user>/comp3607-jeopardy-group-project.git
- cd comp3607-jeopardy-group-project

## Project Structure

| Directory Path                                   | Description                                         |
|--------------------------------------------------|-----------------------------------------------------|
| `src/main/java/com/jeopardy/model`               | Core model classes (`Question`, `Category`, `Player`, etc.) |
| `src/main/java/com/jeopardy/service`             | Game logic, scoring strategies, data loaders        |
| `src/main/java/com/jeopardy/user_interface`      | Swing GUI classes                                   |
| `src/test/java/com/jeopardy/scenarios`           | JUnit test classes                                  |

## Building the Project

| Task                       | Command                                                                 |
|---------------------------|--------------------------------------------------------------------------|
| **Compile the project**   | `mvn clean compile`                                                      |
| **Run tests**             | `mvn test`                                                               |
| **Package the application** | `mvn package`                                                          |

---

## Running the Application

| Terminal                    | Command                                                                 |
|--------------------------|--------------------------------------------------------------------------|
| **Command Prompt**          | `mvn exec:java -Dexec.mainClass="com.jeopardy.user_interface.JeopardyGuiApp"` |
| **PowerShell**          | `mvn --% exec:java -Dexec.mainClass="com.jeopardy.user_interface.JeopardyGuiApp"` |



## Using the GUI
### 1. Load Questions

* Click Load Questions (CSV/JSON/XML).

* Select a question file in CSV, JSON, or XML format.

* The system validates the file and reports how many questions were loaded.

### 2. Configure Players

* Use the Players spinner to select 1–4 players.

* Enter names in the first N text fields.

* Names must not be empty:

If the number of names doesn’t match the selected player count, the game shows an error and does not start.

### 3. Start Game

* Click Start Game.

* The Jeopardy board is generated dynamically:

* Categories become columns.

* Question values become buttons.

* A live score panel on the right displays each player’s current score.

### 4. Answering Questions

* Players click on a point value.

* A dialog displays the question and options A–D.

* The game checks correctness, updates the score using the active scoring strategy, and disables that question’s button.

* Control automatically switches to the next player.

### 5. Ending the Game

* The game ends automatically when all questions have been answered.

* Players may also end the game early using the End Game button.

* The winner is determined based on the highest score.

* New Game resets the interface so another round can be played without closing the application.

