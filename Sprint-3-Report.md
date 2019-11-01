# Sprint 3 Report

### Reflection

**Backend**

The backend team (Christian, Amir) implemented all functionalities of the API. Upcoming issues with the database connections are now solved completely. We are able to request data from the database. The main task with highest priority  right now and for the next weeks would be the integration of the frontend and the backend. This will probably also be the most difficult part of the project.

**Frontend**

The frontend team (Eli, Cameron) have again restructured due to Ed dropping out of the team. We felt that we were not used to our full potential this sprint due to backups related to the database API (technical issues). We believe that once we are able to retrieve the data (and no longer have to rely on meaningless dummy data) we will be able to customize our components and begin _really_ visualizing the data.

### Intended Progress

**Backend**

The backend team intended the following goals to be achieved:
* Completing the API with all its functionalities.
* Writing the documentation about all the modules.
* Building a server with routing ability.
* Integrating the frontend and the backend
* Responding with JSON via API.


**Frontend**

The frontend team had wished to complete the following general tasks:
* Update the field image
* Implement the Heatmap component (even with incomplete data)
* Begin updating the components to use the database API rather than dummy fetches

### Progress Reflection

**Backend**

The backend team was successful with all the mentioned intended goals except the integration of the frontend and the backend part. Some of the documentation needs to be polished. The main problems lied within the task of getting the built server running and setting the paths correctly, but now everything on that matter works perfectly fine.

In Conclusion the issues were fairly limited this time except with the integration.

**Frontend**

As mentioned, the frontend team was not able to make as much progress as desired. Although the API is not 100% up-and-running, some work was still completed. The frontend team began working on getting the backend into a testable state (running the flask server with Oracle library). In addition, some minor features and tweaks were added to the frontend, including a loading state that changes depending on whether or not the Heatmap is fetching data or not – which is visualized with a loading bar. The soccer field image has also been updated to a cleaner version. More documentation has been added to the frontend code, pointing out which portions are related to the 'dummy' fetches and will need to be replaced in the next sprint.

### Future Progress

**Backend**

After the integration is finished, the final part of the project needs to be tackled which will be the machine learning part and the heart of the project. There may be some additional functionalities needed in the API. Those will be created if necessary. 

**Frontend**

We plan on helping Amir and Chris get the API to a testable state, before any further work is done on the frontend. This has turned into a top priority issue. Once the API is running and we are able to retrieve data, our next priority is replacing the dummy fetches with requests to the API. Next, we need to make sure that all of the data routing set up (filtering data based on which dropdown-items are selected) properly works with the real data.

If this is all done in a timely manner, we will begin processing the data into a format that the Heatmap component expects (x,y coordinates).

## Burndownchart_Sprint_3
![Burndownchart_Sprint_3](https://github.com/Eli-Anderson/SoccerHeatmap/blob/master/brundown_sprint_3.png)

# Problems:
As what can be seen through the report the team has not fully achieved the goal of getting everything together - this includes the team as well. We act still too seperated and are very well aware of this. 
this must come to an end within the next sprint as it concerns the merge of the split branches. Therefore the next report will not have split frontend/backend sections but present the project as one.
The burndown chart does not show even half of the completed tasks, as we used it wrong - next time it will be totally correct as we will assign the tasks correctly to their milestones and update them.