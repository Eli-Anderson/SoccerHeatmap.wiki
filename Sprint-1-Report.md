## Introduction

Our group was tasked with creating an application that will display soccer statistics based on in-game events in the form of a heatmap. Our solution is a single-page web application using the REACT library for Javascript to construct the user interface and python for the backend and interaction with the database. We have divided into two teams for the front-end and back-end, with Eli, Cameron, and Edward for the frontend, and Christian and Amir for the backend, with the two teams coordinating to make sure the two parts interact as intended.

----

## Intended Progress

### UI

Our goal for the UI for sprint 1 was to create a skeleton of what will eventually be linked to the backend to allow the user to pull the selected data from the database as needed. The plan was to use dropboxes for the event type, the selected team, player and match, with the team selection controlling the options that would populate the player and match selection. You would also be locked out from selecting player or match until a selection is made for team. A random waiting time will be used when selecting in order to simulate an API call to the database. Once the back-end is more developed, the UI will be able to populate the drop-box options with teams, players, and matches from the database.

### Back-End

Our goal for sprint 1 was to be able to retrieve data from the database. We also wanted to be able to query specific (filtered) data.

## Progress Reflection

### Front-End

As was intended, the UI of our web app includes dropboxes which will later be used to filter queries to our database. This was built without much issue. One aspect of our frontend that we had intended to complete during this sprint, that is getting an empty heat map onto our UI, was not completed. This is something we intend to carry into sprint 2.

### Back-End

First of all we needed to connect to the database within our Python back-end-component. This took due to our lack of experience and hardware issues from the database side much more time than actually planed, but was successfully finished and functions well. This satisfies the first requirement of the back-end-teams goals for sprint 1: Being able to retrieve data from the database.
After the accomplishment of the first goal we decided to implement the query for the teams described in the front-end-part before. This was done quite well after some issue handling with the SQL statements. Thus the second requirement of sprint 1 for the back-end-team is satisfie within which lie implications for the queries and SQL statements for the next sprints, i. e. being able to filter for the match name etc.
Due to the issues with the designated database professor Kleiner gave us permission to work on a different database for the time being to test our back-end-program.

## Problems Encountered

### Front-End

One thing that our group has learned to take more seriously moving forward is communication. We knew that it would be a challenge due to the way that our group has split up responsibilities as well as our physical locations. Moving forward, it would be best to make expectations and intentions clear to the whole team. There were also various issues brought on by the limited experience that many members of our frontend team have in web development, which has led to more time spent researching than may have originally been anticipated. The team now has more reasonable expectations after beginning work on the project.

### Back-End

For the connection with the database we had to manage a few problems like timeout errors received, finding an appropriate driver for the database connecntion with Python, setting up a working connection, setting up the correct paths within the Windows-plattforsm as well as the paths priorities. Another important aspect was improving the maintainability of the database-conncector-module with configuration files containing usernames and passwords for example.
In the beginning the connection issues with the database drained much time, up to the point where we understood that the problem lies within the hardware and has neither to do with our code nor with the chosen drivers.

## Projected Progress
