# Stock Watcher

A small JavaFX application that retrieves manipulated stock prices and shows the latest data as a table or bar chart.

## Built with

![Java](https://img.shields.io/badge/Java-25-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-25-1B6EF3?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## About

This project was created as an individual assignment for **Architecture and Design Patterns (2IS226)** at Uppsala University.

The application uses the **Observer pattern** to distribute incoming stock data. `NetworkRetriever` is the subject and receives new prices from `StockWatcher`. The active table or chart controller subscribes as an observer, and unsubscribes when the view is closed. `NetworkRetriever` is implemented as a singleton.

The main view also lets the user switch between the table and chart views.

## Run

Make sure Java 25 and Maven are installed, then run:

```bash
mvn clean javafx:run
```

The project includes the required `StockWatcher.jar` in `libs/`.

## Diagrams

```mermaid
flowchart LR
    W[StockWatcher] -->|dataInc| N[NetworkRetriever<br/>Singleton / Subject]
    N -->|update| T[TableController]
    N -->|update| C[ChartController]
    M[MainViewController] -->|loads table| T
    M -->|loads chart| C
    T -. unsubscribe on close .-> N
    C -. unsubscribe on close .-> N
```

_Figure: `StockWatcher` sends stock prices to `NetworkRetriever`. The subject notifies whichever table or chart view is currently active._
