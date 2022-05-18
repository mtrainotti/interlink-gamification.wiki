This project introduces a “serious game” for the INTERKIN collaboration environment. The goal of this is to strengthen the collaboration between the team members, measure their engagement, and represent their level of expertise across different dimensions (e.g., management, development, communication, etc.). A project succeeds when the management, the development/deployment and the exploitation dimensions are adequately covered. 

Based on this consideration, the game we have in mind tracks the team members' relevant actions and assigns them the three different kinds of points: management, deployment and exploitation. Specific levels and leaderboards in the dimensions of the different points measure the contribution of a single player to the project. This could be important when the project owner will distribute the shares and, in general, it is a way to recognise each single-player contribution. 

Finally, the idea is to introduce challenges in order to introduce prioritization in the project task execution. As an example, if the project owner requires a task completed in a short time he/she can insert a challenge that doubles the deployment points to the player who will complete it in time. The game is based on relevant action tracking: open a forum discussion, organize a meeting, manage/contribute to a deliverable, etc. This could be a tricky point since it is not so easy to understand when a specific action or a task is completed. In order to handle this in this first release, the points assignment is based on a task/subtask complition.

The gamification is introduced in Interlink via  Interlink Gamification Engine. 

# Architecture
The solution is based on FBK Gamification Engine which is extended in order to fulfil the Interlink requirements and constraints. In Interlink a Game is based on the Interlink Process Structure. The game is configured with a standard distribution point table with associates each task with the set of points (management, development, exploitation). The project owner can at any time change the game configuration at the level of the process/service tree. 

In particular, he/her can: 
- modify the number of points for a specific task 
- modify the thresholds points required to gain the different levels
- add challenges

# Getting started

The project is based on: 
- JDK 11
- MongoDB 
- Spring Boot 

## Configuration
You can set the following configuration parameter in [application.yml](src/main/resources/application.yml)

## Start up

In order to start Interlink Gamification Engine, it is required to run the following command from the project root(profile specific).

- Clone the project with `git clone <gitpath>`
- Compile the project with `./mvnw clean install`
- Start your MongoDB
- Lanch the server with java -DstatsLoggerLevel=INFO -Dimport.dir=<your_import_folder> -jar target/gamification-<version>.jar --spring.profiles.active=no-sec

## Game configuration
In order to configure the Game you have to create a configuration file the template process which maps the Interlink Process Task to the points. In the following file a configuration example. 

[Template](example/game_1.json)

The environment supports different games. The game must be defined using FBK Gamification Engine Language. The following are the specification of the game described in the open chapter.

[Game](example/game_1.json)

You have to copy and put both those files in <your_import_folder>




