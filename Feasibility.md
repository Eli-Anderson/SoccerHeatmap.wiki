### Team Soccer Heatmap
**Eli A., Cameron H., Edward J., Amir E., Christian G.**

***

### Overview
Our team has taken on the challenge of creating a web app capable of handling and analyzing pre-recorded FIFA data and providing a clean user interface for end-users to easily digest information about the game. This information will include (but is not limited to) who scores goals and where from, where penalties occur, and general player formations. The dataset is currently held both in a relational database that would need to be connected to the app's backend and in a raw CSV file. Depending on the team's use of machine learning, we may decide to use the raw data instead of the database.

### Languages
The frontend of the web app will be written in the typical JavaScript, HTML, and CSS. The backend will make use of Python as there are many machine learning libraries available for it. 

### Frameworks, Libraries, and APIs
We are planning to use React as our frontend library. React will provide us with pre-built components and should allow us to streamline UI development. We will make use of component libraries as needed, but we expect to use a heat-map library for helping with visually representing the data. The PEP 305 API for python will be used to retrieve the data from the .csv file as needed.

From the following _example libraries_ there will be a final setup by specific criteria which fit to the requirements of the project (Referring to this web-page "https://www.geeksforgeeks.org/best-python-libraries-for-machine-learning/" last call at 18-09-2019 11:02):
* Numpy: is a very popular python library for large multi-dimensional array and matrix processing.
* Scipy: contains different modules for optimization, linear algebra, integration and statistics
* Scikit-learn: is one of the most popular ML libraries for classical ML algorithms.
* Theano: is a popular python library that is used to define, evaluate and optimize mathematical expressions involving multi-dimensional arrays in an efficient manner.
* TensorFlow: is a very popular open-source library for high performance numerical computation developed by the Google Brain team in Google.
* Keras: is a very popular Machine Learning library for Python. It is a high-level neural networks API capable of running on top of TensorFlow, CNTK, or Theano.
* PyTorch:  is a popular open-source Machine Learning library for Python based on Torch, which is an open-source Machine Learning library which is implemented in C with a wrapper in Lua.
* Pandas: is a popular Python library for data analysis. It is not directly related to Machine Learning. As we know that the dataset must be prepared before training.
* Matplotlib: is a very popular Python library for data visualization. Like Pandas, it is not directly related to Machine Learning.

### Code Repository Organization
The frontend and backend will be hosted on separate servers, allowing for more modularity between the two services (in addition to the backend being able to use Python libraries). This means that the frontend and backend code will be separated out into a separate directories within the repository. The frontend portion of the code will follow the typical Node/NPM directory structure, with `src` and `build` directories. The backend will simply be a Python server which will not need a `build` directory.

### System Organization
![Screen Shot 2019-09-22 at 11 17 28 PM](https://user-images.githubusercontent.com/35443172/65400843-86eaa880-dd92-11e9-9dee-b855611c39f6.png)

### Development

## Non‐Trivial Requirements

### Frontend UI
The UI will provide the user with the ability to select the type of event they want to see and filter by player, team, or match, and display the retrieved information to the user, using the locations from our dataset as the points on the map.

### Backend Data Analysis
The analysis of the backend data will be executed by using Python Machine-Learning-libraries. Python provides many different libraries for that kind of work as mentioned in **"Frameworks, Libraries, and APIs"**.
The datasets are received as raw data or requested from the relational database and are processed within the deep learning logic. The results are passed to the front-end UI by the API.

---
**Questions to be processed by the AI:**
1. In which formation do the teams play and does the formation change during the game?
2. From which area do the teams attempt a goal preferably?
---

In the light of the fact that we are not experienced in the field of machine learning yet, we will choose the actual libraries later based on our questions. The libraries to be chosen should be able to provide functionalities for the integration in a layer-based software architecture. They also need to offer functionalities to process raw data in .csv format or from the relational database and writing into the database. For the beginning we go with trial and error.

In our opinion it brings a huge advantage if the database can be accessed by the front-end and the back-end asynchronously and independently from each other. This means in particular that the database is updated after the back-end processed the raw data. It also means that the back-end is working on analysis all the time in the background creating new results and updating the database with these fresh results.

### Discussion About Database

##### The First Question

* The algorithm has to check the match lineup and continiously watch the game. The algorithm has to decide whether the setup has changed or no. In addition it should check on each substitution of players.
* **Approach:**
    1. Get the starting math lineup from the database.
    2. Check on any substitution of players for the lineup.
    3. Check after each break of the following for the lineup: Initialize with start of the game; After half break; On each goalkeeper kick out.

##### The Second Question

* The algorithm has to decide wheteher it was an goal attempt or not. There are two kinds of attempts we have to consider.
* First and the easier one is the check for any event that caused any kind of break in the game, like fouls, or corners etc.
* Second and more difficult to decide are attempts within the game flow without any breaks. We will try to make the algorithm check this on the ball posession of the goal keeper or very short posession of the ball for the team on their own half of the matchfield near their own goal. This should indicate a player defending the goal who is not the keeper.
* As well as the scenarios described above in which players posess the ball in their own half of the matchfield followed by a rather slow paassing game within their own team plus high range shots in the oponnents half of the matchfield to a teammate, as this might be a counter strike after a goal attempt.

* **Approach:**
    1. First and easiest, check for each scored goal, hence these are successful goal attempts. Save the position of the player who scored the goal shortly before, because that is also the position of the ball while the goal attempt. This can be requested from the database.
    2. Second and more diffuclt, the algorithm has to use its own processed events of goal attempts which were not successful and save them.
    3. Process the preffered area of goal attempts from the data above and save them in the datebase.

##### Conclusion

* From that data we are hopefully able to get the position of each goal attempt process a result of the preferable area of the goal attempts.


## Wireframes

### Home Page
![](https://i.ibb.co/Y2hzMPY/Heatmap-Wireframe.png)
(heatmap picture taken from https://www.reddit.com/r/soccer/comments/aammuh/cristiano_ronaldo_s_heatmap_of_the_season_so_far/)

Selecting team should narrow the results for player and match to only players in that team and matches that team has played. If player is left alone, stats for the whole team will be shown, if match if left alone, all the team's games will be shown. 

## Division of Labour
Cameron, Edward, and Eli will work on the user interface while Amir and Christian will work on the backend, however these roles are not set in stone we may help eachother as needed.

## Deliverables and Milestones
### Sprint 1
* As a user, I want to be able to see a map of a soccer field.
* As a user, I want to select filters based on match events (Team, Player, Match, Event Type)
* As a developer, I want to be able to retrieve the data from the database.
* As a developer, I want to be able to query specific (filtered) data.