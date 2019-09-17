### Team Soccer Heatmap
**Eli A., Cameron H., Edward J., Amir E., Christian G.**

***

### Overview
Our team has taken on the challenge of creating a web app capable of handling and analyzing pre-recorded FIFA data and providing a clean user interface for end-users to easily digest information about the game. This information will include (but is not limited to) who scores goals and where from, where penalties occur, and general player formations. The dataset is currently held both in a relational database that would need to be connected to the app's backend and in a raw CSV file. Depending on the team's use of machine learning, we may decide to use the raw data instead of the database.

### Languages
The frontend of the web app will be written in the typical JavaScript, HTML, and CSS. The backend will make use of python as there are many machine learning libraries available for it. 

### Frameworks, Libraries, and APIs
We are planning to use React as our frontend library. React will provide us with pre-built components and should allow us to streamline UI development. We will make use of component libraries as needed, but we expect to use a heat-map library for helping with visually representing the data. The PEP 305 API for python will be used to retrieve the data from the .csv file as needed. (Details about machine learning libraries for python here, maybe?)

### Code Repository Organization

### System Organization
![](https://i.ibb.co/2vFhnG4/diagram.png)
### Development

## Non‐Trivial Requirements

### Frontend UI
The UI will provide the user with the ability to select select the type of event they want to see and filter by player, team, or match, and display the retrieved information to the user, using the locations from our dataset as the points on the map.
### Backend Data Analysis

## Wireframes

### Home Page
![](https://i.ibb.co/Sy7qxF3/Soccermap.png)
Selecting team should narrow the results for player and match to only players in that team and matches that team has played. If player is left alone, stats for the whole team will be shown, if match if left alone, all the team's games will be shown. 
### Match Analysis

## Deliverables and Milestones
### Sprint 1
* As a user, I want to be able to see a map of a soccer field.
* As a user, I want to select filters based on match events (Team, Player, Match, Event Type)
* As a user, I want to be able to use the filters and see the raw data.
* As a developer, I want to be able to retrieve the data from the database.
* As a developer, I want to be able to query specific (filtered) data.