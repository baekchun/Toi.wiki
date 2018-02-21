# ToI
- [ToI](#toi)
    - [Team](#team)
    - [User Interface](#user-interface)
    - [Milestones](#milestones)
        - [Week 1 - 2 (Due Feb. 20)](#week-1---2-due-feb-20)
        - [Week 3 - 4 (Due Mar. 6)](#week-3---4-due-mar-6)
        - [Week 5 - 6 (Due Mar. 27)](#week-5---6-due-mar-27)
        - [Week 7 - 8 (Due Apr. 10)](#week-7---8-due-apr-10)
        - [Week 9 - 10 (Due Apr. 24)](#week-9---10-due-apr-24)

## Team

Bertha Hu
* Github: [Berthskies](https://github.com/Berthskies)
* E-mail: bertha@jhu.edu

Sung Woo Park
* Github: [ggomaeng](https://github.com/ggomaeng)
* E-mail: sungwoo@jhu.edu

Baekchun Kim
* Github: [baekchun](https://github.com/baekchun)
* E-mail: bkim57@jhu.edu

## User Interface

![Login Page](https://github.com/baekchun/Toi/blob/master/screenshots/login.png?raw=true)

![Landing Page](https://github.com/baekchun/Toi/blob/master/screenshots/landing.png?raw=true)

![Menu](https://github.com/baekchun/Toi/blob/master/screenshots/menu.png?raw=true)

![Graph](https://github.com/baekchun/Toi/blob/master/screenshots/graph.png?raw=true)

## Milestones

### Week 1 - 2 (Due Feb. 20)

1. Explore around in OpenCV and familiarize ourselves.

1. Process images properly to analyze only stools

1. Figure out base case for detection
    1. Color
    1. Number of shapes
    1. Size
    1. Shape -- number of corners

1. Create infrastructure for app

1. Create login page

### Week 3 - 4 (Due Mar. 6)
1. Continue base case for detection if incomplete.
    1. Color
    1. Number of shapes
    1. Size
    1. Shape -- number of corners

1. White balance images

1. Filter raw data to provide analytics.
    1. Implement relationships of stools based on color, shape, size, etc.
    1. Catalog detected stools based on healthiness
    1. Create health score, based on analytics

1. Functioning login page

1. Functioning home screen

### Week 5 - 6 (Due Mar. 27)
1. Implement suggestions based on healthiness of stools
    1. Dietary suggestions
    1. Warnings for health issues

1. Start working with hardware!
    1. Take an Image with Raspberry Pi
    1. Implement light / proximity sensor
    1. Send image from Raspberry Pi to the backend
    1. Design / prototype waterproof case and mount for the toilet
    1. Get reimbursement on Raspberry Pi, filament, camera, sensor

### Week 7 - 8 (Due Apr. 10)

1. Implement backend.
    1. Language: Python
    1. Web framework: Django REST framework
    1. Databases: PostgreSQL
    1. Deployment: Heroku 
    1. Secure storage of user logins
    1. Store each user’s history of stool
    1. Use Python and Django as web framework
    1. Use PostgreSQL for database
    1. Implement computer vision algorithm created in previous weeks to detect healthiness of stool
    1. Implement data analytics portion of stool scores from previous weeks
         1. Incorporate frequency of bowel movements to data

1. Implement frontend.
    1. Login page splash screen
    1. Home page that has overall health score of user
    1. Implement Firebase for login / realtime data storage
    1. Push notifications for...
         1. Change in frequency of bowel movements
         1. Bad bowel movement
    1. Analytics page which shows weekly, monthly, yearly, and overall data
         1. Ability to select individual events and see more details
    1. Summary page of each individual bowel movement
    1. Settings page

### Week 9 - 10 (Due Apr. 24)

1. Continuation of week 7-8 with building the app and infrastructure. Most, if not all, should be complete.

1. Finishing touches! Polishing everything up.






