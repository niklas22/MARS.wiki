# MARS - Modern analytic running system

MARS is a project from three students, currently studying in Hagenberg, Austria. MARS should track the current steps of each user, and later on constantly check the users heart rate. The collected data will be uploaded to a Java based REST server, which will hold all data. The data can be accessed through a web interface, based on the Google Web Toolkit. The mobile operating system which is used is iOS.

## Key features
* iOS App
* Apple Watch Extension
* JAX-RS Web-Server (REST based)
* Google Web Toolkit and Polymer based web frontend
* Pedometer
* Statistics
* Heart rate monitor in later release

## Team
* Martin Macheiner - Server and Web interface
* Christian Floh - iOS App
* Niklas Mayr - Apple Watch and iOS App

## Workflow

1. Setup project (repositories, server, database)
2. Make mockups and prototype implementation
3. Make server accessible for all platforms (Web and iOS)
4. Establish connection to server
5. Implement pedometer functionality
6. Write web frontend
7. Make pedometer data accessible for all platforms

## Upcoming features
* Burnt calories
* Heart rate monitor
* Login Form

## Effort Estimation

| Package                 | Time estimation   |   Time wasted  | Person  |
| :---------------------- |:-----------------:|:--------------:|:------:|
| Project setup           | 2h                | 4h             | All
| App UI prototype        | 3h                | 3h             | CF
| Watch UI prototype      | 3h                | 0h             | NM
| Server db setup         | 3h                | 2h             | MM
| Pedometer functionality | 8h                | 8h             | CF, NM
| Web interface prototype | 10h               | 10h            | MM
| App Login               | 3h                | 6h             | CF, NM
| App statistics          | 6h                | 0h             | CF, NM
| Watch functionality     | 4h                | 8h             | NM
| TOTAL                   | 44h               | 41h            |