# Game Box

This is a web application with a stateless server of a game box in which a user can play several games. I intend to make this a game platform in which multiple users can play and interact in the same game, but I have not learned how the server can actively communicate with the clients. I believe that I can achieve the goal in the future with WebSocket. 
Note: I do not use AI in this project at all. The main purpose of this project is to learn programming and computer science.

# Games

Blackjack
<img width="1885" height="921" alt="image" src="https://github.com/user-attachments/assets/1956a80a-3832-4d8b-af5d-d58885478ac7" />


Flip Stud 

Flip Stud 2

# Requirements

Java 17
Maven

# Installation

Clone the repository:

<code> git clone <https://github.com/AndyZhan0623/andyzhan0623.github.io> </code>

Open the project in your IDE or navigate to the project directory.

Install dependencies and build the project using the appropriate build tool.

# Usage

Operate the main method in GameboxApplication to start the whole thing.

# Architecture

Domain : The absolute core component of the project. All logic and rules of a game are implemented here. Other components invoke APIs in domain. 

Infrastructure : This component is responsible for the persistence of various game data. I plan to make feature "game history" for users by taking advantage of this. Additionally, since the server of this project would be stateless, it is necessary to record and update these data frequently so the server knows what is happening.

Input/Output : This component is responsible for connecting Domain to the webpage which users interact with. There are two layers in this component. The inside layer, which includes services and controllers, plugs the outside inputs into the Domain APIs and returns the snapshot of the game to the front-end, while the outside layer, which is the front-end, grabs this snapshot and generate appropriate UI to users for further interaction. 

Authentication : This component is responsible for the authentication of a user. 

# Project Structure
```
andyzhan.gamebox/
        domain
                game // All games and game-related stuff;
                        blackjack
                        card
                                Card
                                PokerCard
                        Deck
                        Hand
        infrastructure
                database
                        converter // Converts the id between the type in the database and the type of the id field;
                        entity // All entities;
                        id // Value object id, used by GameContext, BlackjackPlayer, etc objects that may be searched directly. The value inside is still Long;
                        mapper // Converts between the domain object and the entity;
                        repository // JpaRepository
        service // Invokes the methods in domain or infrastructure to handle requests indirectly
        controller // Windows that directly handle the request. Invokes methods in services.
        
```

# Development History: Introduction

This is not a log of how I built the project. This is a record of how the project evolved from a console-based program into a web application. This reflects my thought process along the way this project evolves. More than a development history of the project itself, it is a development history of my understandings of computer programming. To see what the history exactly is, please check 
<div>
        <a href="https://github.com/AndyZhan0623/andyzhan0623.github.io/blob/main/Development%20History%3A%20Overview.md">Development History: Overview</a> <br>
        <a href="https://github.com/AndyZhan0623/andyzhan0623.github.io/blob/main/Development%20History%3A%20Technical%20Details.md">Development History: Technical Details</a>
</div>


# Contributors

AndyZhan0623
