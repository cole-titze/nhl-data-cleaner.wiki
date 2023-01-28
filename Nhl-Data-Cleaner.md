# Overview
This is a part of a larger project found [here](https://github.com/cole-titze/releases/wiki/NHL-Game-Predicting-Project).
The premise of this program is to take data collected by the [Nhl Data Getter](https://github.com/cole-titze/nhl-data-getter) and clean this data into machine learning ready tables. We create features from basic statistics (like average goals and goals against) to inferred statistics (like a team's win ratio in the last 5 games). Once these data objects are created, they are stored in the database for the machine learning program to grab.

# Architecture Diagram
![architectureDiagram](https://user-images.githubusercontent.com/95884122/215291225-51848cd3-5213-4ef5-9537-d015146adcb8.png)

This is the overall execution architecture of the program. Entry initializes the objects and injects the dependencies to business logic. The business logic layer calls to the data access layer to grab the raw data. The business logic then cleans the raw data into the desired features and hands the objects to the data access layer to store them in the database.