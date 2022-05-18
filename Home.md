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
You can set the following configuration parameter in application.yml file


## Start up

In order to start Interlink Gamification Engine, it is required to run the following command from the project root(profile specific).

- Clone the project with `git clone <gitpath>`
- Compile the project with `./mvnw clean install`
- Start your MongoDB
- Lanch the server with java -DstatsLoggerLevel=INFO -Dimport.dir=<your_import_folder> -jar target/gamification-<version>.jar --spring.profiles.active=no-sec

## Game configuration
In order to configure the Game you have to create a configuration file the template process which maps the Interlink Process Task to the points. 


{

    "gamification": {

      "template" :
      {
        "_id" : "null",
        "name" : "Game One",
        "filename": "game_one.json",
        "tagList" : [ 
          "my_process_one", "my_process_two" 
        ],
        "taskList" : [ 
          {
            "id": "one",
            "management" : 1000,
            "development" : 30,
            "exploitation" : 100,
            "completed" : false,
            "subtaskList" : []
          }, 
          {
            "id": "two",
            "management" : 40,
            "development" : 100,
            "exploitation" : 40,
            "completed" : false,
            "subtaskList" : [
              {  
                "id": "two-one",
                "management" : 1000,
                "development" : 30,
                "exploitation" : 100,
                "completed" : false
              }
  
            ]
          }
        ]
      }
    }
  }


The environment supports different games. The game must be defined using FBK Gamification Engine Language. The following are the specification of the game described in the open chapter.

{

  "interlink": {

    "game": {
      "id": null,
      "name": "gioco_1",
      "owner": "long-rovereto",
      "domain": "",
      "actions": [
        "update_player_points"
      ],
      "tasks": [],
      "rules": null,
      "concepts": [
        {
          "obj": {
            "id": "1",
            "name": "management",
            "score": 0.0,
            "periods": {
              "weekly": {
                "start": 1601071200000,
                "end": null,
                "period": 604800000,
                "identifier": "weekly",
                "capacity": 0,
                "instances": {}
              },
              "daily": {
                "start": 1601071200000,
                "end": null,
                "period": 86400000,
                "identifier": "daily",
                "capacity": 7,
                "instances": {}
              }
            }
          },
          "type": "eu.trentorise.game.model.PointConcept"
        },
        {
          "obj": {
            "id": "1",
            "name": "development",
            "score": 0.0,
            "periods": {
              "weekly": {
                "start": 1601071200000,
                "end": null,
                "period": 604800000,
                "identifier": "weekly",
                "capacity": 0,
                "instances": {}
              },
              "daily": {
                "start": 1601071200000,
                "end": null,
                "period": 86400000,
                "identifier": "daily",
                "capacity": 7,
                "instances": {}
              }
            }
          },
          "type": "eu.trentorise.game.model.PointConcept"
        },
        {
          "obj": {
            "id": "1",
            "name": "exploitation",
            "score": 0.0,
            "periods": {
              "weekly": {
                "start": 1601071200000,
                "end": null,
                "period": 604800000,
                "identifier": "weekly",
                "capacity": 0,
                "instances": {}
              },
              "daily": {
                "start": 1601071200000,
                "end": null,
                "period": 86400000,
                "identifier": "daily",
                "capacity": 7,
                "instances": {}
              }
            }
          },
          "type": "eu.trentorise.game.model.PointConcept"
        }
      ],
      "levels": [],
      "expiration": 0,
      "terminated": false,
      "settings": {
        "statisticsConfig": {
          "development": "weekly",
          "management": "weekly",
          "exploitation": "weekly"
        },
        "challengeSettings": {
          "disclosure": {
            "startDate": 1591178400000,
            "frequency": {
              "value": 7,
              "unit": "DAY"
            }
          }
        }
      }
    },
    "rules": [
      {
        "gameId": null,
        "name": "update_development_points",
        "id": null,
        "content": "package eu.trentorise.game.model\n\nimport eu.trentorise.game.core.Utility;\n\n//declare any global variables here\nglobal Utility utils;\n\nrule \"update_development_points\"\nwhen\n    InputData( $development : data[\"development\"])\n    $pc : PointConcept(name == \"development\")\nthen\n    utils.log(\"apply \\'update development points\\'\");\n    Double development = $development != null ? (Double) $development : 0;\n\n    \n    $pc.setScore($pc.getScore() + development);\n    update($pc);\nend",
        "inputStream": {}
      },
      {
        "gameId": null,
        "name": "update_management_points",
        "id": null,
        "content": "package eu.trentorise.game.model\n\nimport eu.trentorise.game.core.Utility;\n\n//declare any global variables here\nglobal Utility utils;\n\nrule \"update_management_points\"\nwhen\n    InputData( $management : data[\"management\"])\n    $pc : PointConcept(name == \"management\")\nthen\n    utils.log(\"apply \\'update management points\\'\");\n    Double management = $management != null ? (Double) $management : 0;\n\n    \n    $pc.setScore($pc.getScore() + management);\n    update($pc);\nend",
        "inputStream": {}
      },
      {
        "gameId": null,
        "name": "update_exploitation_points",
        "id": null,
        "content": "package eu.trentorise.game.model\n\nimport eu.trentorise.game.core.Utility;\n\n//declare any global variables here\nglobal Utility utils;\n\nrule \"update_exploitation_points\"\nwhen\n    InputData( $exploitation : data[\"exploitation\"])\n    $pc : PointConcept(name == \"exploitation\")\nthen\n    utils.log(\"apply \\'update exploitation points\\'\");\n    Double exploitation = $exploitation != null ? (Double) $exploitation : 0;\n\n    \n    $pc.setScore($pc.getScore() + exploitation);\n    update($pc);\nend",
        "inputStream": {}
      }
    ],
    "challengeModels": []
  }
    
    
  }
}

You have to copy and put both those files in an IMPORT_FOLDER




