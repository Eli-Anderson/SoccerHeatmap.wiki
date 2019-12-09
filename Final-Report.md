Prepared by: Eli A., Chris G., Amir H.

## Abstract

Soccer, or football as it is known to most of the world, is the most popular and watched sport planet-wide. A seemingly countless number of games are played each season. In recent years an effort has begun to record discrete data from these games in the form of _events_. This data has been compiled from thousands of matches and made publicly available. In preparation for a future project for a University of Hannover capstone group, these millions of rows of data have been cleaned and entered into a relational Oracle SQL database.

The events recorded in this dataset include X,Y coordinates, player name, team name, event type, and more. This allows for a visualization of the events using a map-like tool. Our goal for this semester was to create this tool to retrieve, aggregate, visualize, and analyze the recorded soccer data stored in the database. The web application uses a Python backend running a Flask server for handling API requests and connecting to and querying the database. The frontend is built using Javascript and React, with Material-UI as the styling library of choice. The two servers are hosted separately and connect via CORS requests.

## Introduction

The application is to be hosted on a web server and accessed using a desktop browser. A single-page view is presented displaying multiple filtering options for the data to query. Upon selecting a set of filters, a query is initiated and the heatmap is populated with data-points. The heatmap is laid overtop of an image of a soccer field so it is easy to identify exactly where on the field each specific event occurred. The application filters allow for a broad range of datasets.

## Soccer Heatmap

Today, soccer is not only a sport enjoyed globally – it is also an impressively large industry. The amount of data collected from soccer games today is staggering and overwhelming. The typical fan simply cannot digest all of the information that is available, and the majority of the time the data is released in user-_un_friendly forms like Excel sheets. The dataset that our web application uses originally came from a spreadsheet with exactly these issues. After this data was cleaned and stored in a relational database, it became easier to create a front-facing application to provide a better user experience when analyzing.

## Teamwork Reflection



## Conclusion

