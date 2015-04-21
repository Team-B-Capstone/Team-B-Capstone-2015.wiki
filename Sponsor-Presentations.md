## Table of Contents
* [S-Store MIMIC by Professor Kristin Tufte](#MIMIC)
* [Firefox OS Data Backup and Restore by Mozilla](#FFOS)
* [Corporate Carpooling by NAVEX global](#carpool)
* [eLearning Platform in Accessibility by Dr. Sam Sennott](#elearning)
* [Curated Docker by Brandon Sanders](#docker)
* [Simultaneous MediaWiki by Brandon Sanders](#wiki)
* [Facebook Reputation by Brandon Sanders](#reputation)

<a name="MIMIC"/>
#### S-Store MIMIC by Professor Kristin Tufte
* A demo for the S-Store system using the MIMIC database
* A Web / Android project
* S-Store is a high velocity Database for big data, using persistent state (in memory DB)
* Focuses on historical data
* Project is part of BigDawg architecture demo
* Data: MIMIC database is real patient info: waveforms, bedside monitoring, streams of data
* Concept: emulate real-time ICU monitoring
* **Front end site is required**
* Monitor waveforms, raise alarms on site, show monitoring dashboard of sorts
* Side add if time allows: Google watch alerts for Doctors
* Technology: S-Store client already written in Java. Will require us to touch occasionally
* Communicates with REST API via JSON. WebUI is usual webstack - Javascipt. Google watch is Android.
* Flexible tech
* Project will be used in demos at Intel
* We can get feedback from Doctors
* We can decide on a regular Android app vs Google watch app as a team
* Must be open source: GPL or MIT
* Priorities: 1) Webapp, 2) Watch App
* Plan is Spring term planning, Summer term coding.
* Working in parallel with backend team.


<a name="FFOS"/>
#### Firefox OS Data Backup and Restore by Mozilla
* Firefox OS is a smart phone OS: uses Gecko on top of Linux / Android. Has extra hardware capabilities available via Javascript. Can configure SIM, bluetooth etc.
* Entire UI is a webapp. The screen is HTML5 + Javascript  /Gecko / Gonk (Linux) based on Androird.
* Most of our work would be in Gaia (webapp)
* Gaia is Javascript libraries for devs, messaging APIs
* The problem: users don't have constant / reliable network connectivity.
* Phones are low end, can be unreliable: data loss is a big problem
* 10% of users want a backup / recovery system
* SD cards and USB flashdrives are common data storage solutions
* Project: a web app targeting Firefox OS
* Backup as much user data as possible to an SD card
* Also restore
* Can run completely offline
* Tasks:
  * Audit all types of data, classify by permissions type
  * Implement backup / restore for as many as possible
  * Store / read from SD card
  * Prioritize the least privileged data types
  * Must be compatible with Firefox OS 1.0 - 1.4
* Deliverables: Write webapp, user docs, put it all on GitHub, submit app to marketplace, write a blog post.
* Challenges:
  * Auditing data types across versions
  * Implement compatibility across versions
  * Test across versions
  * Well tested, has automated unit tests
* Will be provided with devices



<a name="carpool"/>
#### Corporate Carpooling by NAVEX global

* The problem:
 * Lots of employees driving lots of cars
 * Get them to carpool and build relationships
* goal: 500 employees: 250 cars 1 day a week
 * Connecting riders
 * Build relationships between coworkers while commuting
* As an employee I can:
  * Create a profile with preferences
  * Pick a location to meet, days of week to carpool, time to arrive / leave work
  * How many people I can drive
  * A fun avatar picture
  * Create a carpool
    * Name the carpool, set the meetup area, set carpool capacity
    * Set a carpool profile (talkers, coffee drinkers, sports talk, smokers)
    * Driving schedule (rotation, days of week, time of day)
    * Statistics (leaderboards, competition)
  * Find employees near me who want to carpool (map view)
  * Be notified of new carpools nearby
  * Request to join a carpool
  * Send messages to carpoolers
  * Reminders of upcoming carpools
  * Opt out of carpool temporarily or permanently
* AS a NAVEX Global team member I can:
  * See leaderboards: top carpools by:
    * Most people in car
    * Most days of week
    * # of miles saved per month
    * Longest established carpool
  * Participation by office location
  * See map of all carpools by office location
* App features
  * Available anytime, anywhere (web app)
  * Fun user experience
  * Easy to use on mobile
  * Only NAVEX employees can join
  * Secure: protect employee info
  * Source on GitHub (MIT, GPL)
  * Unit tests, functional (acceptance) tests
  * Tech stack: open ended: rails, django might be good.
  * Web primarily, maybe native Android app.
    * Responsive web design
    * Must be stable
  * Backend stack of choosing (hosting..)
  * Company is flexible in how they will host themselves.
  * Sponsor schedule: very available, in person and remoe.
  * Have stakeholders in HR.
  * Branding: allow client to style with their color / logo.

<a name="elearning"/>
#### eLearning Platform in Accessibility by Dr. Sam Sennott
* Mission: Combine good teaching and technology
* Responsive eLearning platform
* Goal: teach Braille in a fun way.
* Innovation: a) interactive eLearning experiences, b) engaging educational gaming, c) Social networking
* Process: focus groups, survey, iterative tech dev, single case designs, quasi-experimental design
* Some sort of web based platform
 * User management / group management
 * Social media integration (Facebook / Twitter)
   * Send challenges, collaborative learning
* Adaptive learning / feedback for increased motivation\
* Instructional gaming component
* User friendly
* Users can obtain certificates
* Scalable
* Database
* Integration with other learning platforms
* Integration with future iOS / Android Apps
* Tasks / requirements:
  * Platform evaluation study: use Java for backend
  * Primary goal: build solid / flexible backend
  * 1/2 of team on front end, 1/2 of team on back end
    * User / group management
      * Credentials, profiles, game scores, lesson management, grades...
* Open source
* 5 year plan, very open

<a name="docker"/>
#### Curated Docker by Brandon Sanders
* Containerization
  * Making choices about your container-based stack
  * Select how to handle 6 common DevOps concerns
  * Build an environment and give it to user (fully scripted)
    * Select APIs, stack, implement REST API using stack
    * Do it the Docker Way (blogs)
  * Script it
    * Vagrant / VirtualBox for dev
    * Amazon for prod
    * Make it very simple to try out

<a name="wiki"/>
#### Simultaneous MediaWiki by Brandon Sanders
* Like Google docs but for MediaWiki
* HTML5 / Javascript
* Goals:
  * Asynchronous, fast, responsive, scalable
  * Integrated with visual editor
  * Add mode to visual editor
* Challenges:
  * Need to change model baked into Wiki, which is linear
* Well specified

<a name="reputation"/>
#### Facebook Reputation by Brandon Sanders
* "More useful than Linked endorsements"
* Facebook App
* Claim your reputation from other sites (LinkedIn, Ebay...)
* Give rep to other people
* Goals:
  * Aggregate + wield reputation
  * "Viral coefficient greater than 1.0"
* Working with sponsor:
  * Agile
  * Available: office hours, email, IRC...
  * Weekly meetings
