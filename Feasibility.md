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
![](https://i.ibb.co/2vFhnG4/diagram.png)
![](https://mail-attachment.googleusercontent.com/attachment/u/3/?ui=2&ik=a86b651989&attid=0.1&permmsgid=msg-a:r-384683410296370687&th=16d5c2ece286ea3c&view=att&disp=inline&realattid=f_k0vuwcw40&saddbat=ANGjdJ_yxbon6xDAZZ8iZNXqJFkLZ6jTpbtbSSNi2pbV9s0u5H12X0itrjsXo8_Hi5scCx9tM1WXvWs3fLt82AEFNRoUtMI1iFwfLxS919lfp-hkAj48s1qeuk3wTL6yp4tj0NkCrMTNJI0WuITUTEjNlWx2p2TcPpCfdej4BQBsf3CfWpfoAcEkyA1vFYZYlzcX3o1PP8ppqpc4L_-dU-7k-wL-DnyVyqz00m1kXv6KZMRD7DIx3nLnc0wnzNrIcK8cz9Uio8DcrN-AfLKm01jjWsrwTwKXcEDsg32WJMlZt72SZot1QiY9rFVXqb74fe6PHVW7zGctxbICrbIKaStWulIZcj44F4z4ARUhkVXkC8ReMBFeZZgn5Gwyo0bWiFJMNVcz7YL3Yh8_IYwt_TBD3BVhoQPKFiBHdb85JlU1csyO0LCisFC00vBXp3U00mH7_ngCweou6bvPjaVydGBMdV1o-W_N5i8WS1F7bQVe1WYrq49Cewl-TRWfiehZajkSC4sKxsVVgTVJoIFQJbKzj-Q2Q_cDDFtY6B4UinNGUGhtMolmMLWAj8P18iohStEIgsd8jWi6yKq270ZGOSHrnZiF3rw_X0cOZe4YWHZ979e_kEsHwNMJW8HjX9GrcCMZqlJYZ9u49_iE8M3Xl6JxlojezNLtyiRdxS7xpRfYYq9FrrcwOlA5rTq6-qg)
### Development

## Non‐Trivial Requirements

### Frontend UI
The UI will provide the user with the ability to select the type of event they want to see and filter by player, team, or match, and display the retrieved information to the user, using the locations from our dataset as the points on the map.

### Backend Data Analysis
The analysis of the backend data will be executed by using Python Machine-Learning-libraries. Python provides many different libraries for that kind of work as mentioned in **"Frameworks, Libraries, and APIs"**.
The datasets are received as raw data or requested from the relational database and are processed within the deep learning logic. The results are passed to the front-end UI by the API.

**Questions to be processed by the AI:**
1. In which formation do the teams play and does the formation change during the game?
2. From which area do the teams attempt a goal preferably?

In the light of the fact that we are not experienced in the field of machine learning yet, we will choose the actual libraries later based on our questions. The libraries to be chosen should be able to provide functionalities for the integration in a layer-based software architecture. They also need to offer functionalities to process raw data in .csv format or from the relational database and writing into the database. For the beginning we go with trial and error.

In our opinion it brings a huge advantage if the database can be accessed by the front-end and the back-end asynchronously and independently from each other. This means in particular that the database is updated after the back-end processed the raw data. It also means that the back-end is working on analysis all the time in the background creating new results and updating the database with these fresh results.

## Wireframes

### Home Page
![](https://i.ibb.co/Y2hzMPY/Heatmap-Wireframe.png)
(heatmap picture taken from https://www.reddit.com/r/soccer/comments/aammuh/cristiano_ronaldo_s_heatmap_of_the_season_so_far/)

Selecting team should narrow the results for player and match to only players in that team and matches that team has played. If player is left alone, stats for the whole team will be shown, if match if left alone, all the team's games will be shown. 

## Division of Labour
Camera, Edward, and Eli will work on the user interface while Amir and Christian will work on the backend, however these roles are not set in stone we may help eachother as needed.

## Deliverables and Milestones
### Sprint 1
* As a user, I want to be able to see a map of a soccer field.
* As a user, I want to select filters based on match events (Team, Player, Match, Event Type)
* As a developer, I want to be able to retrieve the data from the database.
* As a developer, I want to be able to query specific (filtered) data.