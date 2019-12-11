# Progress Journal
## Elijah Anderson

### Wednesday 12/11/19:
#### Hours - 5
* Began and completed final demo video
* Fixed major merge conflict issues in master branch
* Looked over Final Report, fixed some grammar/typos
* Added in missing section on Ethical Considerations

### Tuesday 12/10/19:
#### Hours - 4
* Completed presentation slides
* Merged my PR because no one else would review it...
* More work on the Final Report
* Presentation

### Monday 12/9/19:
#### Hours - 9
* Fixed an issue where you could not click events when using filter-by-team/match
* Did some tinkering with adding in a drag behavior for selecting multiple data-points
   - Could not get this to work super well, so I scratched it
* Did some cleaning up and created a PR for my updates
* Created the Google Slides doc for our presentation and added content for my slides
* Created the Final Report wiki doc and began working on it
* Fixed some more issues on the branch that were causing crashes
* Rewrote some things so the Heatmap component does not have to fetch player names constantly, they are all stored at the App level now


### Sunday 12/8/19:
#### Hours - 5
* Worked on filtering out Players that do not have any data we can visualize
   - This required a bit of a rework with how the searchbar functions. Rather than sending API requests when the input changes, we now request all players with data at the start, then filter that list based on the search input
* Began working on setting up more information for specific events when they are clicked on the Heatmap
   - Required a bit of a 'hack' due to the Heatmap library not allowing any direct way to handle this

### Wednesday 12/4/19:
#### Hours - 3
* Worked on filtering out Teams and Matches that do not have any data we can visualize
   - This means either they have no actual data, or the data does not include `pos_x` and `pos_y`
* Talked a bit with Amir about how we could handle this with the player searchbar as well

### Saturday 11/30/19:
#### Hours - 2
* Continued Sprint 5 Report
* Merged my own PRs due to lack of responses
* Uploaded Sprint 5 Burndown chart

### Thursday 11/28/19:
#### Hours - 1.5
* Continued Sprint 5 Report
* Completed the implementation of all event-types for all currently available methods (players and matches)

### Tuesday 11/26/19:
#### Hours - 4
* Continued work on the 'search by match' functionality
   - Completed this and created a PR
   - Since no one was responding, I implemented the API functionality myself
   - Fixed the API endpoint only returning home games (now returns home and away)
* Fixed some odd bugs in the heatmap library (sizing issues due to the field image loading after the heatmap)
* Updated the UI a bit
* Created and started to work on the Sprint 5 Report

### Saturday 11/23/19:
#### Hours - 5
* Continued work on the 'search by match' functionality
   - Basically got this finished up. It required a bit of backend/API work.
   - Currently only searches for home games, so we need to add in away games as well
* Updated team on my progress
* Reached out to Cameron to see if he has any progress or questions on his task

### Wednesday 11/20/19:
#### Hours - 2
* Began working on implementing the 'search by match' functionality
* Messaged team about functionality the API still needs (not much of a response)

### Sunday 11/17/19:
#### Hours - 1
* Completed Player search bar

### Wednesday 11/13/19:
#### Hours - 2
* Worked on Sprint 4 presentation
* Fixed bug in Firefox causing crashes
* Implemented more Event types for player data on Heatmap (with Chris' help on the backend)
* Fixed issue where Event coordinates were inverted and scaled improperly
* Closed out Sprint 4 issues
* Created Sprint 5 issues

### Tuesday 11/12/19:
#### Hours - 1
* Worked on Sprint 4 presentation
* Attempted to track down a bug that is causing random crashes for Chris

### Monday 11/11/19:
#### Hours - 4
* Fixed API to use multiple cursors and allow for concurrent connections
* Some reorganizing of frontend code to make use of concurrent requests
* Met with Chris, Amir, and Cameron to talk through issues and goals for the next couple days

### Sunday 11/10/19:
#### Hours - 2
* Fixed some issues in the backend API (typo and fixed the `/fouls` route)
* Set up the frontend to use real data for a Player selector
* Set up the player selector to fetch player foul data to the Heatmap
* Set up the Heatmap to take data from the API and format it properly (add the proper structure, plus map the coordinates to the image size)

### Friday 11/8/19:
#### Hours - 1.5
* Added some comments to my test branch and pushed it out so Cameron (or anyone) can maybe make some progress on it
* Created the issues in ZenHub for the tasks we planned on getting done this sprint
   - Added some instructions to these issues to help us get them completed
* Sent a lot of messages out to the team and Cameron to try to get everyone on the same page

### Thursday 11/7/19:
#### Hours - 4
* Solved the library issues when trying to run the backend server
* Fixed some errors in backend api that would not allow testing
* Worked on replacing dummy calls with real ones, but was running into issues where Flask does not support concurrent connections
* Began looking over the backend API and noting what features we will probably need in the future

### Wednesday 10/30/19:
#### Hours – 2
* Filled out team evaluations
* Tried to test the backend makeshift API endpoint by installing the Oracle dependency, but ran into errors
* Tried to see if Amir/Chris could send us some sample data in the form that it will eventually be in so we can continue testing the frontend
* Created Sprint 3 Report Wiki and filled out the majority of the frontend portions

### Monday 10/28/19:
#### Hours – 1.5
* Continued with wrapper component
* Tested random data with Heatmap wrapper
* Merged test branch and help get the backend branch merged so Amir & Chris can test their API

### Sunday 10/27/19:
#### Hours – 1.5
* Worked on creating the Heatmap.js wrapper component and overlaying it on the field image
* Updated the field image to one without a watermark
* Spoke about progress this sprint and what needs to be done next

### Wednesday 10/16/19:
#### Hours – 2.5
* Created several new issues for future sprints
* Created a new goal for this sprint (I figured we could make a little more progress before the sprint is technically over)
* Began working on passing dummy data through to a blank heatmap component
* Began working on Sprint 2 report
* Communicated with frontend team on progress and goals for today
* Created Sprint 2 PR. Closed issues.

### Monday 10/14/19:
#### Hours - 0.5
* Chatted with Ed again; looked over his PR
* Approved Ed's PR after he updated with fixed formatting

### Sunday 10/13/19:
#### Hours – 0.5
* Chatted with Edward and got a status report on his Issue he was working on
* Helped Edward with some frontend coding
* Assigned a couple issues to help get things rolling
* Sent a message to Cameron about making progress on the heatmap library

### Friday 10/11/19:
#### Hours – 1
* Spoke with the frontend team about switching roles in the team
* Chatted with Chris about backend progress
* Added several new Issues to ZenHub for this sprint and future sprints
* Talked with Edward about making progress this weekend


### Friday 10/4/19:
#### Hours – 3
* Installed MaterialUI for styling components
* Created filter components for Event, Team, Player
* Implemented state for filtering data
* Implemented test/mock API calls for retrieving data


### Monday 9/23/19:
#### Hours – 0.5
* Used create-react-app and created the initial frontend structure

### Tuesday 9/17/19:
#### Hours – 0.5
* Read through the feasibility report and PPT
* Transferred over some info from PPT -> Github
* Small updates to the feasibility report

### Sunday 9/15/19:
#### Hours – 0.5
* Created base feasibility wiki doc
* Filled out some basic info in the feasibility report

### Friday 8/30/19:
#### Hours – 0.5
* Created the repository
* Created this journal

### Wednesday 9/4/19:
#### Hours - 0.25
* Updated prospectus doc with my info