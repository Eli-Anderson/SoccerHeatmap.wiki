# Prospectus

[Google Doc](https://docs.google.com/document/d/1K3HjBuzee_hpVZWTIgAQncMojEuNA58HDLWKWvzD-tc/edit?usp=sharing)

Title: “Creating and analyzing heat maps for soccer data”
Team: Christian Gerner, Amir H. Ebrahimzadeh, Cameron Helme, Edward Johnson, Eli Anderson

## Team Description

### Cameron Helme: 
Cameron is a Computer Science student at Grand Valley State University who is currently searching for employment in the software engineering field. His strength lies in writing software in languages such as C, Java, and Python. Cameron has some experience with back-end web development using PHP and NoSQL databases, as well as limited experience in front end development using frameworks such as React and VueJS.

### Amir H. Ebrahimzadeh:
Amir is a Computer Science student at the University Of Applied Sciences Hannover. He has begun with the studies in the year 2017. His strength lies mainly in the theoretical and abstract fields of all sorts and in his creative way of approaching problems. Especially, mathematical and algorithmic thinking represent his foundational abilities. He has great experience in Java, JavaScript and in all kinds of front-end web development languages.

### Christian Gerner:
Christian is  a Computer Science student at the University Of Applied Sciences Hannover. His strength lies in software engineering and theoretical computer science. He’s familiar with languages like C/C++, Java, Python. He’s able to design and implement easy to medium software by using databases and frameworks like Angular or older technologies.

### Eli Anderson:
Eli is a Computer Science student at Grand Valley State University. He has experience in full-stack web development, including working with NodeJS backends, MySQL databases, and React and Bootstrap frontend libraries. He likes working with UI and UX, but also enjoys server programming. Eli is proficient in JavaScript, but also has experience with Java, Python, and C.

### Edward Johnson:
Edward is a Computer Science student at Grand Valley State university. He has experience with Java, Python, C, SQL databases, NoSQL databases, network programming, and using R for statistical analysis. His strength are adaptability to new languages and tools and application of problem solving to meet project goals. 

## Anticipation of Growth Areas

### Cameron Helme: 
Although I am very interested in machine learning, I have not studied it beyond a theoretical level. I am excited to learn how to implement machine learning algorithms to a specific application. I am also not very experienced in UI design, which seems to be a key aspect of our project. I plan to learn more about each of these things as we move forward with development.

### Amir H. Ebrahimzadeh:
I am also very interested in machine learning, Python and in Databases. I have no to little experience with them all. Python constitutes a fundamental programming language for machine learning. It provides many libraries for the development in that field. I would very lovely start to build up my skills in all those fields.

### Christian Gerner:
I am very interested in machine learning and usable GUIs. As I have little to no experience in these areas, I’d like to achieve a level of competent usage. Python seems to hold great potential in this field. I’d especially like to be able to implement usable GUIs. Other than the technical aspects of this project I’m very interested in the international aspect of developing in different environments in different countries.

### Eli Anderson:
I am most interested in UI/UX design and server or API programming. I have some experience in those fields, but I feel like I can improve my skills. Most of all, however, I want to work on my teamwork abilities, as I have not had much of any experience with group projects. Finally, I want to become more familiar with workflow tools like ZenHub, which will help me keep track of progress. I am excited to create a real, purposeful, and usable app!

### Edward Johnson:
I am interested in how our program will be able to pull and use information from the keggle database depending on what we need, as though I have worked with SQL databases in the past, I have not developed any programs that could interact and pull information from a database on command. GUIs are not my strongest suit, but I am interested in how our program will be able to display this data in an easily digestible way and provide a user-friendly interface to allow the user to customize what information they want to see. If we decide to make our program a web-based one, I have little experience in web development but it is a skill I am interested in acquiring. Finally, though I have no experience in machine learning, I'd like to see if we can make the program analyze the data on some level and provide helpful conclusions or even predictions. 

## Project Description

General Idea:
Due to the fact that nowadays soccer games are electronically recorded and encoded more and more often, this project aims the target of visualizing many important occurring events in a soccer game on a heat map. These events include fouls, shot on goal or corner kicks which build the foundation for more subtle and detailed analysis.
The encoded data will be pulled from publicly available databases, i. e. on “Kaggle” (e.g. “Football events”, “European soccer database supplementary”). One relational database with cleaned and uploaded data will be made accessible for the usage for this project. Recorded data may include match, teams, type of event, players involved in event, position of event on the field and much more.

The concrete idea is to generate a plot of all events in a single game (or for a single team over several games) such that a heat map like display of events on the field is created. Both the type of event as well as the player involved in the event shall be made visible in some easy to interpret way. The ultimate goal of this display would be to conclude information about team tactics such as starting formation (e.g. 4-4-2 or 3-4-3 etc.) and which player has which position in the formation. This analysis could be automated or semi-automated. Since team formation information is available for some games, these could be used as training data in order to analyze the quality of the designed analysis algorithm.
Technology-wise there are no specific requirements, the system should be using data from a relational database and database connection, as well as where to find which kind of information in the database, should be configurable.

## Description of intended features/backlog

App should be able to:
* Retrieve data from API or database (Kaggle)
* Sort data by different factors (teams, players, games, etc.)
* Display this information in a user friendly manner

## Anticipated Platform / Tooling

We intend to use Python for the back-end machine learning side of things, as well as a React framework for the front-end component of our app.

## Ethical considerations

(2.02) *Not knowingly use software that is obtained or retained either illegally or unethically.*

(3.07) *Strive to fully understand the specifications for software on which they work.*

(3.09) *Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates.*

(3.13) *Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized.*

(5.02) *Ensure that software engineers are informed of standards before being held to them.*

(6.07) *Be accurate in stating the characteristics of software on which they work, avoiding not only false claims but also claims that might reasonably be supposed to be speculative, vacuous, deceptive, misleading, or doubtful.*

(6.08) *Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work.*

(7.08) *In situations outside of their own areas of competence, call upon the opinions of other professionals who have competence in that area.*