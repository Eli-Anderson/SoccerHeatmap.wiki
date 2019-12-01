# Sprint 5 Report

### Reflection

The app's functionality has essentially doubled, with the addition of searching for data by match. The API's functionality is increasing as well. Although there was a lack of communication/teamwork again this sprint, a decent amount of progress was made. The backend code was cleaned up, and the API endpoints have been expanded.

### Intended Progress

- [x] Create search bar for finding specific players (to replace the 10K+ list of players)
- [x] Implement API endpoints for finding a specific team's matches
- [x] Implement API endpoints for retrieving a specific match's data (team names, scores)
- [x] Implement API endpoints for retrieving a specific match's event data (heatmap data)
- [x] Implement the filter-by-match component on the frontend UI
- [x] Link the heatmap to use data provided by the filter-by-match component
- [x] prepare ML
- [x] Do ML !Just a prototype yet!

### Progress Reflection

The majority of the intended goals were completed, except for the ML issues. The core functionality of the app is now present, but some interesting additions can/will still be made in the coming weeks – this should make the app both more aesthetic as well as more interesting to use.

Christian for ML:
The ML-part made progress in theory at least. I've been able to get a superficial understanding of what to do, as well as being able to set all tasks.
The original goals for ML have been dropped, for many reasons, and the new goal will be a classic classification problem: "The machine will be able to calculate the penalty of a foul: red, yellow or no card."
For the calculation I will use all foulcommit data and going for an input vector like positionx, positiony, elapsed at least and maybe more. This has to undergo some testing for usable results. I will do a classic split(train60, veri20, test20), even i'm not sure if i will skip verification, this will depend on the possible processing-iterations in the remaining time. As for most of the control params i will go for state-of-the-art-methods and even the "easier" of them, like ReLU. The network will be dense and contains few layers, again: depending on time there will be improves - but this should guarantee there are at least results that makes any sense.
The chosen environment is Keras - I was able to set up a working local prototype on my laptop as well as claiming a power-pc for the real processing. The processed results will be logic results by not being a scalar but a 3D-Vector, this will prevent illogical relations between the results - a yellow card won't be twice as good as no card nor half worth of a red card.


### Future Progress

* Implement heatmap visuals for entire team
* Filter players, matches, teams so only ones with heatmap data are shown
* Research (and implement if possible) comparing two entities (players, teams, matches) using the heatmap
* Look into solving the 'slowness' of the new dropdowns (due to the amount of data in them)
* finish the described ML tasks and get all issues done


## Burndown Chart Sprint 5
![Burndownchart_Sprint_5](https://github.com/Eli-Anderson/SoccerHeatmap/blob/master/burndown_sprint_5.png)

# Problems:

Amir ran into issues getting his backend to run, due to Oracle Instant-client not installing (or being installed) properly.

We have had more issues with lack of communication. We are still not working as an efficient team.

ML:
A real good ML-Application takes more than 2 weeks.
The Power-Pc has to be setup and added to the HS-Network. TIME IS SHORT! I'll do my very best though!