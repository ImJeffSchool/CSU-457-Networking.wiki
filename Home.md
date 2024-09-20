# PsyDuck's Game Show

## Team Members
Chris Beall, Ben Ayala, Jeffrey Markham

## Objectives
To develop a python-based simple multiplayer online trivia game using a client-server architecture. In essence, this game will mirror the content of the game show, "Jeopardy." Implementing the game will teach fundamental concepts of networking and socket programming in a hands-on manner. The basic form of this game will include a minimum of two players and a maximum of four players, with the server acting as the "host". This game will involve a client-server architecture, where the server is going to listen to incoming connections and respond to clients. In a round-robin fashion, players will take turns selecting categories and prize levels. The player who's turn it is will then get a short-time to respond. If they are correct, they win the prize and may make another selection. If they are incorrect, the question is opened up to the rest of the players, and whoever responds quickest, and correctly, will take the prize.  

## Scope
**Inclusions**
- A server-client architecture
- A clearly defined messaging protocol for the client-server architecture
- Game logic: each player will alternate in taking turns. During a player's turn, that player will choose a category and a dollar amount. The game will then respond to this player's selection by displaying a corresponding trivia question. 
- Multiplayer Capabilities: The game will allow multiple clients to connect and play against each other in a turn-based fashion.
- Various Error Handling (graceful handling of common errors) and informative error messages to the user
- Synchronized game state across all clients
- Network connectivity implements either symmetric or asymmetric encryption
- Player disconnections should be handled gracefully


**Exclusions**
- Additional features within the GUI such as "invite friends" or "play against CPU". The UI for this project should be a simple web UI

## Deliverables
- Source Code
- Source Code Documentation
- Presentation of the project

## Timeline
**Key Milestones:**
- Sprint 0: Form teams, Setup Tools, Submit SOW
- Sprint 1: Socket Programming, TCP Client Server (Sept 22-Oct 06)
- Sprint 2:  Develop Game Message Protocol, Manage Client connections (Oct 06-Oct 20)
- Sprint 3:  Multi-player functionality, Synchronize state across clients. (Oct 20-Nov 03)
- Sprint 4:  Game play, Game State (Nov 03-Nov 17)
- Sprint 5: Implement Error Handling and Testing (Nov 17-Dec 6)

**Task Breakdown:**
- Sprint 0: Form teams, Setup Tools, Submit SOW
  - Import SOW markdown into github (0 hours)
  - Import readme into github (0 hours)
  - Setup version control in github (0 hours)
- Sprint 1: Socket Programming, TCP Client Server (Sept 22-Oct 06)
  - Add tasks to this as more information becomes available
- Sprint 2:  Develop Game Message Protocol, Manage Client connections (Oct 06-Oct 20)
  - Add tasks to this as more information becomes available
- Sprint 3:  Multi-player functionality, Synchronize state across clients. (Oct 20-Nov 03)
  - Add tasks to this as more information becomes available
- Sprint 4:  Game play, Game State (Nov 03-Nov 17)
  - Add tasks to this as more information becomes available
- Sprint 5: Implement Error Handling and Testing (Nov 17-Dec 6)
  - Add tasks to this as more information becomes available

## Technical Requirements
**Hardware:**
- CSU Computer Science Lab Machines

**Software:**
- Python
- Tkinter (GUI Library)
- Socket Programming (TCP)
- Windows 11
- Linux
- VSCode 
- Implement client-server architecture capable of at least two simultaneous clients
- Client must take the following arguments:
  - -h (help show the player how to connect, and play)
  - -i ip address of the server (required argument)
  - -p listening port of the server]
  - -n DNS name of the server
- Server must take the following arguments
  - -h (help show the user how to run the server)
  - -i host-ip
  - -p port

## Assumptions
- [State any assumptions that are being made about the project, such as network connectivity or availability of resources.]
- Server is able to maintain an open port for clients to connect to.
- Each client has 1 port dedicated to the game application for connection with the game server.

## Roles and Responsibilities
- Primarily, it is the responsibility of person to develop and test code for this project
- Ben Ayala (Developer)
  - Responsibilities: Developing code, testing code, focus on implementation of GUI for server and clients
- Jeff Markham (Developer)
  - Responsibilities: Developing code, testing code 
- Chris Beall (Developer)
  - Responsibilities: Developing code, testing code

## Communication Plan
- Our team's primary communication channel will be discord. 
- Given that each sprint is two weeks long, the frequency of team meetings should be twice a week
- Decision making will be team-based, and as such, each team member's input will be considered equally in terms of design choices, code assignment, etc.

## Additional Notes
- [Include any other relevant information or considerations that are specific to your project.]
