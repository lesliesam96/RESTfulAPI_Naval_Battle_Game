

# 🛳️ Battleship Game — Client–Server Java Application

A **Java-based Battleship game** implemented with a **client–server architecture** using **RESTful HTTP communication**.
The project demonstrates backend API design, client–server interaction, and game state management using industry-standard tools.

**Author:** Leslie Tientcheu

---

## 🎥 Demo Video

▶️ **Watch the demo:**


https://github.com/user-attachments/assets/cc772e71-6692-447a-aa03-e38644340819



---

## 🧩 Project Overview

This project is composed of two main components:

* **Battleship Server** — A Spring Boot REST API managing game logic and state
* **Battleship Client** — A Java HTTP client used to interact with the server

The client communicates with the server to:

* Start a new game
* Fire shots
* Stop a game
* Retrieve game results

---

## 💻 Technologies Used

* **Java 17**
* **Spring Boot**
* **Maven**
* **REST APIs (HTTP / JSON)**
* **JUnit & Mockito** (testing)
* **Postman** (API testing)
* **JMeter** (load & performance testing)

---

## 🎮 Battleship Client

A lightweight Java client that interacts with the Battleship server via HTTP requests.

### Prerequisites

* Java 17+
* Maven
* Running Battleship Server

### Running the Client

The compiled JAR file is located in:

```
battlesClient/target/battlesClient-1.0-SNAPSHOT.jar
```

Run the client with:

```bash
java -jar battlesClient-1.0-SNAPSHOT.jar
```

### Configuration

The client connects by default to:

```
http://localhost:8080/api/v1/battleships
```

Make sure the server is running at this address before launching the client.

### Output Files

After a game finishes, the client generates a results file:

```
<teamName>-battleships-<gameId>.txt
```

This file contains the total number of shots fired during the game.

---

## 🧠 Battleship Server

The server is a **Spring Boot REST application** responsible for game lifecycle management and validation.

### Prerequisites

* Java 17+
* Maven

### Build & Run

1. Build the project:

```bash
mvn clean install
```

2. Run the server:

```bash
java -jar battleships-1.0-SNAPSHOT.jar
```

The server starts on:

```
http://localhost:8080
```

---

## 🔌 REST API Endpoints

### Health Check

* **GET** `/api/v1/battleships`
* Confirms the API is running

---

### Start a New Game

* **POST** `/api/v1/battleships/game/start`
* **Body:**

```json
{
  "teamName": "YourTeamName"
}
```

* Starts a new Battleship game for the specified team

---

### Fire a Shot

* **GET** `/api/v1/battleships/game/fire`
* **Parameters:**

  * `gameId`
  * `cell` (e.g. `A1`, `B2`)
* Fires a shot at the specified cell

---

### Stop a Game

* **POST** `/api/v1/battleships/game/stop`
* **Body:**

```json
{
  "gameId": "your-game-id"
}
```

* Stops an ongoing game

---

## 🧪 Testing & Quality

The project includes:

* Unit tests (JUnit, Mockito)
* API tests (Postman)
* Load and performance tests (JMeter)
* Validation of error handling and game state consistency

This ensures robustness, correctness, and scalability of the application.

---

## 👩‍💻 Author

**Leslie Tientcheu**
Junior Software Engineer
🔗 GitHub: [https://github.com/lesliesam96](https://github.com/lesliesam96)
🌐 Portfolio: [https://samanthapeak.com](https://samanthapeak.com)

---

