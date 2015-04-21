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

<a name="elearning"/>
#### eLearning Platform in Accessibility by Dr. Sam Sennott

<a name="docker"/>
#### Curated Docker by Brandon Sanders

<a name="wiki"/>
#### Simultaneous MediaWiki by Brandon Sanders

<a name="reputation"/>
#### Facebook Reputation by Brandon Sanders
