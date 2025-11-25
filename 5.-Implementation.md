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
- git clone https://github.com/dingding1707/comp3607-jeopardy-group-project.git
- cd comp3607-jeopardy-group-project

## Project Structure

| Directory Path                                   | Description                                         |
|--------------------------------------------------|-----------------------------------------------------|
| `src/main/java/com/jeopardy/model`               | Core model classes (`Question`, `Category`, `Player`, etc.) |
| `src/main/java/com/jeopardy/service`             | Game logic, scoring strategies, data loaders        |
| `src/main/java/com/jeopardy/user_interface`      | Swing GUI classes                                   |
| `src/test/java/com/jeopardy/integration`           | JUnit test classes                                  |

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

* The winner is determined based on the highest score. If two or more players have the highest score, a tie is declared.

* New Game resets the interface so another round can be played without closing the application.

### 6. Process Mining Log

* At the start of each game, the system automatically creates a process mining event log (`game_event_log.csv`).

* The file is generated in the `comp3607-jeopardy-group-project/logs` directory.

* From that point on, every significant user interaction and system action is chronologically appended to this file.

* Interactions include `Start Game, Load File, File Loaded Successfully, Select Player Count, Enter Player Name, Select Category, Select Question, Answer
Question, Score Updated, Generate Report, Generate Event Log, Exit Game`.

* Each log entry records (in this format): `Case_ID | Player_ID | Activity | Timestamp | Category | Question_Value | Answer_Given | Result | Score_After_Play`

* If a pre-existing process mining log is present, the system appends the new game’s events to the existing file rather than creating a separate file.

### 7. Summary Game Report

* At the end of each game, the system automatically generates a summary game report (`summary_report.txt`).

* The file is saved in the `comp3607-jeopardy-group-project/report` directory.

* The report provides final scores and a full turn-by-turn rundown: player name, selected category and question value, question text, given answer, correctness, points earned, and running total.

* If an older version of the report is present, the system replaces it with the new `summary_report.txt` generated at the end of the game.

