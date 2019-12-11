Prepared by: Eli A., Chris G., Amir H.

## Abstract

Soccer, or football as it is known to most of the world, is the most popular and watched sport planet-wide. A seemingly countless number of games are played each season. In recent years an effort has begun to record discrete data from these games in the form of _events_. This data has been compiled from thousands of matches and made publicly available. In preparation for a future project for a University of Hannover capstone group, these millions of rows of data have been cleaned and entered into a relational Oracle SQL database.

The events recorded in this dataset include X,Y coordinates, player name, team name, event type, and more. This allows for a visualization of the events using a map-like tool. Our goal for this semester was to create this tool to retrieve, aggregate, visualize, and analyze the recorded soccer data stored in the database. The web application uses a Python backend running a Flask server for handling API requests and connecting to and querying the database. The frontend is built using Javascript and React, with Material-UI as the styling library of choice. The two servers are hosted separately and connect via CORS requests.

## Introduction

The application is to be hosted on a web server and accessed using a desktop browser. A single-page view is presented displaying multiple filtering options for the data to query. Upon selecting a set of filters, a query is initiated and the heatmap is populated with data-points. The heatmap is laid overtop of an image of a soccer field so it is easy to identify exactly where on the field each specific event occurred. The application filters allow for a broad range of data.

## Soccer Heatmap

Today, soccer is not only a sport enjoyed globally – it is also an impressively large industry. The amount of data collected from soccer games today is staggering and overwhelming. The typical fan simply cannot digest all of the information that is available, and the majority of the time the data is released in user- _un_ friendly forms like Excel sheets. The dataset that our web application uses originally came from a spreadsheet with exactly these issues. After this data was cleaned and stored in a relational database, it became easier to create a front-facing application to provide a better user experience when analyzing.

#### Backend

The backe end part is the backbone of the project and contains the entity modules which represent the tables in the database, the _factory_ which is responsible for all queries and the machine that may that can predict card types by a given event. It provides functions to receive data from the database. Evidently, there is also a separate _connection_ module for the bridge to the database. All functions are used from the front end via the API. This way of approaching the matter ensures a clean separation between the logic in the back end and the responsibilities of the front end.

The Flask server that the API runs on uses the facade pattern, where the API endpoints have no backend logic. Instead, they point towards functionality that is held in a _factory_ in which connections to the database are created, queries are performed, and results are returned. Although Flask is generally regarded as a primitive framework, it provides the tools that we required for a small, simple web server. Flask proved to be a quick and easy way to get our application up and running.

The machine that can calculate card types by an given event is a Keras 2-layered-dense-network due to the restrictions in our hardware and the time left. It uses state-of-the-art approaches in optimization(Adam) as well as in the first layers activation(Relu) and mean-squared-error for the loss function. For the result layer we used Sigmoid rather than Relu due to the fact that there is no ordinal scaling between cards and Sigmoid translates the values into vectors that represent a probability rather than a simple value - i.e. if you will set a yellow card to 1 and a red to 2, how is a red card double the worth of a yellow? Although what shall the machine do if a result is 1.5? To avoid that a vector is used categorical with Sigmoid. Early stopping was ignored since it was found to be unnecessary.

The machine is able to do predictions like mentioned above and has proven to be 100% accurate.

This is related to an issue in the preprocessing. The preprocessing and understanding of how ML works was the main point in this task. We encountered two problems: in the first iteration we did not carefully split our testing and training data so, that the testing data had no card values at all - only datasets without a card-penalty had been in the testing data. This led to a bad correctness in the predictions in the testing. In the second iteration after some changes we got a total different problem, the machine was guessing 100% correct on the testing data, because the it "learned" in even the first epoch the penalty-pattern. This might related to some kind of overfitting-problem that could be addressed in future usage. As well as to implement something in the Frontend that actually uses the machine.


##### Frontend

The frontend of the application is built with Javascript using the React library. React is the most popular frontend web library and provides both ease of use and deep customizability. We chose this library because our team members wanted to either learn how to use React or strengthen their skills. Each filter component and its logic is held separately and rendered only when needed. Most of the data-fetching is done by the main App component on initial load, but there are a few components that required specialized requests to function. The general order of functionality is as follows:
   1. The page is loaded and a small amount of generic data is requested and stored for later use.
   2. An event type is selected, displaying further filter options
   3. A choice is made to search by player, team, or match
   4. Depending on which option was chosen, a more specific filter is selected
   5. The heatmap is then updated with the data and the user can click on specific points

## [Sprint 6 Burndown Chart](https://drive.google.com/file/d/10sxsmmRiEEkIVa0eprY6lE_FkMQ-3zJf/view?usp=sharing)

The reason for the steep drop-off this sprint is due to the machine learning issue taking longer than expected. We ran into many issues which forced us to pare down the issue's requirements. In addition, the machine learning issue could have been broken up into smaller issues, which would have helped the burndown chart follow the traditional stair-step form.

## Ethical considerations

(2.02) *Not knowingly use software that is obtained or retained either illegally or unethically.*

As a team, we ensured that all frameworks and libraries were both open-source and free to use for educational projects.

(3.07) *Strive to fully understand the specifications for software on which they work.*

We worked to learn as much about our duties as we could. We used the project as a means to solidify our knowledge of web applications, Python, React, APIs, and machine learning.

(3.09) *Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates.*

In general, we tried to keep our expectations moderate when planning sprints. We did not give unreasonable estimates to Professor Kleiner, and we worked hard to fulfill the ones we did provide.

(3.13) *Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized.*

The data we were provided with came directly from Professor Kleiner and the University of Hannover. We did *not* use data from outside sources which may have unethically gotten.

(5.02) *Ensure that software engineers are informed of standards before being held to them.*

We tried to make it clear of the expectations/standards that we all had for each other. We did have some issues with members not fulfilling these expectations, and we tried to resolve this with respectful communication.

(6.07) *Be accurate in stating the characteristics of software on which they work, avoiding not only false claims but also claims that might reasonably be supposed to be speculative, vacuous, deceptive, misleading, or doubtful.*

We were truthful in our descriptions of our work, the application, and our team. We did not hide our failures or embolden our successes. We understand that this project is less about the final product and more about the processes to get there (teamwork, project management, etc.)

(6.08) *Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work.*

We did our best at fixing all bugs and issues present in the application. If an issue was found, it was immediately made known and worked on.

(7.08) *In situations outside of their own areas of competence, call upon the opinions of other professionals who have competence in that area.*

For the most part we did not need to call for expertise, but we did get an outsider's (who had professional experience in the industry) opinion on the machine learning aspect of the project.

## Teamwork Reflection

Our team dealt with a variety of internal issues throughout the semester – the largest and longest of which was a general lack of communication. It may be easy to say the root of this was the distance between our members, but in any case we struggled to keep scheduled meetings and basic group updates. Roughly half way through the semester two team members dropped out, leaving only three of us to complete the project. We also had problems with the team members contributing prior to this, as well.

Our team could definitely have benefited from more regular communication and from using a different media than strictly Slack chat. Because of the time difference between America and Germany, Slack chat proved to be a decent-at-best utility for our communication, and we should have attempted to use either Slack's audio call feature or some other audio/video software. We believe that direct, verbal communication would have proven to be more effective for our team.

On a positive note, however, our teamwork did improve as we made our way towards the end of the semester. We felt more comfortable working together and communicating our progress and needs. We were able to complete all of our projected sprints. We agree that if we would have had the intensity and cooperation in the beginning of the semester as we had in the last couple sprints, we would have seen much more progress in the application.

## Conclusion

Although our team ran into speed bumps all along the way, we worked hard to produce a functional application that fulfills its purpose. As with any project, there is still much room for improvement. The application is a good start on a project that could be expanded and fill a specific niche in the industry. Over the course of the semester, we learned a number of important lessons in project management, teamwork, programming, and especially communication – both from our failures and our successes.

If we were to begin this same project again, with what we now know, we would take more time to plan out our ideas for the project be careful in the feasibility and do prototypes. We have learned the importance of project management – it is not just bureaucracy for bureaucracy's sake. It is needed in the long-run to collect all possible issues and fill out your backlog, because then you are able to both envision a "finished" product and see the roadmap to get there. We would spend more time talking to our team members about progress, challenges, and solutions – this is how _good_ teams function well. Our broad vision was not only blurred by the lack of project management, but also because of stifled communication. We realize now that it is key to pass ideas to each other, because no one can do everything on their own. On a related note, we felt that a leader would have been beneficial or even necessary. Although it may seem fine on paper for everyone to have the same role, in our case it would have helped to have someone, with that vision of the finished product, able to guide the team towards success. We were each pulling in our own directions instead of confidently striding together. Most of these issues just described could never be solved by taking a CS class. These are problems that _will_ arise in any project, and you can only solve them once you have experienced them. This project was beneficial to our personal growth, as it has been the most realistic to the "real world".