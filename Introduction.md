## Team Members

| Name | Student ID | Github Username |
|------|------------|-----------------|
| Daria Hypolite| (put id here) | dingding1707 |
| Sonali Maharaj | 816034459 | lillyem |
| Sonia Mohammed | (put id here) | soniarosem |


## Project Scope

The Multi-Player Jeopardy Game project involves designing, developing, testing, and documenting a
local, turn-based quiz application that supports 1 to 4 players on a single device. The system loads
Jeopardy-style questions from external data files (CSV, JSON, or XML) and manages the full
gameplay cycle, from setup to scoring to final reporting.

The scope of the project includes:

### 1. Gameplay Functionality
- Support for 1–4 players playing sequentially.
- Allow players to select a category and question value on their turn.
- Present the question, accept an answer, determine correctness, and update scores.
- Prevent reuse of questions and detect end-of-game conditions (all questions answered or early exit).
- Display final scores and ranking.

### 2. Reporting & Logging
- Generate a summary report (PDF, TXT, or DOCX) containing:
  - Final scores
  - Full turn-by-turn history
  - Player choices, answers, correctness, and running totals.
- Automatically generate a Process Mining event log in CSV format containing:
  "Case_ID, Player_ID, Activity, Timestamp, Category, Question_Value, Answer_Given, Result, Score_After_Play"

### 3. Software Design & Architecture
- Apply Object-Oriented Design and all five SOLID principles.
- Implement at least three software design patterns (e.g., Strategy, Factory Method, Observer, Template Method).
- Organize the application into maintainable modules
 
### 4. Testing 
- Develop JUnit tests for:
  - Parsing logic
  - Gameplay flow
  - Scoring mechanics
  - Report generation
  - Logging functionality
- Use Maven for building, packaging, and dependency management.
- Maintain a clean and organized GitHub repository with version history.


