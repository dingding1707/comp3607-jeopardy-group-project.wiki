# Design Patterns Implemented (more design patterns to be added)
## Factory Pattern
- **Usage:** GameDataLoaderFactory to create file parsers based on file extensions.
- **Justification:** Used for centralised object creation so that it is easy to add new file formats and the client does not need to know concrete parser classes.

## Strategy Pattern
- **Usage 1:** GameDataLoader interface to parse files based on file extensions.
- **Justification 1:** To follow the Open/Closed Principle so that new formats can be added without modifying existing code.

- **Usage 2:** SummaryReportGenerator interface to generate reports.
- **Justification 2:** To allow different report formats to be implemented.

- **Usage 3:** ScoringStrategy interface to calculate scoring.
- **Justification 3:** To allow more scoring strategies to be added.

## Observer Pattern
- **Usage:** GameEventLogger interface to log events for process mining.
- **Justification:** To allow multiple logging destinations without minimal coupling and to follow the Single Responsibility Principle to separate game logic from logging.

# SOLID Applications
## Single Responsibility Principle(SRP)
- * CSVParser only handles CSV parsing.
- * CsvGameEventLogger only handles event logging to CSV files.
- * TextSummaryReportGenerator only manages player data and scoring.
- * Player only manages player data and scoring.
- * Question only represents a game question.

## Open/Closed Principle(OCP)
- * New file formats can be added to GameDataLoader.
- * New report formats can be added to SummaryReportGenerator.
- * New logging destinations can be added to GameEventLogger.

## Liskov Substitution Principle(LSP)
- * GameDataLoader implementations can be used interchangeably.
- * GameEventLogger implementations provide the same logging interface.
- * SummaryReportGenerator implementation generate reports consistently.

## Interface Segregation Principle(ISP)
- * GameDataLoader only has file loading methods for implementation.
- * GameEventLogger only has logging methods for implementation.
- * SummaryReportGenerator only has report generation methods for implementation.

## Dependency Inversion Principle(DIP)
- * GameController depends on GameDataLoader interface and not concrete parsers.
- * Game depends on GameEventLogger and SummaryReportGenerator interfaces.
