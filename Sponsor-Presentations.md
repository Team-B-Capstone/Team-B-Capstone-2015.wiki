## Table of Contents
* [S-Store MIMIC by Professor Kristin Tufte](#MIMIC)
* [Firefox OS Data Backup and Restore by Mozilla](#FFOS)
* [Corporate Carpooling by NAVEX global](#carpool)
* [eLearning Platform in Accessibility by Dr. Sam Sennott](#elearning)
* [Curated Docker by Brandon Sanders](#docker)
* [Simultaneous MediaWiki by Brandon Sanders](#wiki)
* [Facebook Reputation by Brandon Sanders](#reputation)
* [Inventory System by Nick O'Connor](#inventory)
* [Log Analysis by Conway](#log)
* [System Health Dashboard by Conway](#health)
* [Time Card App by Conway](#timecard)
* [Gerrit Frontend Rewrite by Clark and Greg](#gerrit)
* [Android Time Management App by Wayne Haythorne](#time)
* [Real Estate Decision App by Ursina Teuscher + Dan](#decision)
* [ViceKeeper Retirement Savings app by Dan](#vice)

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

##### Follow up Questions
    * **You mentioned that you're available to meet with your capstone team frequently - would you be
    able to (or want to) meet with the team once a week, once every two weeks, etc?**
      * **Along those lines, do you prefer to meet in person or remotely?**

    My preference is to meet in person with the team weekly. I find that keeps the project moving along well. 
    I am flexible and open to discussion if the team feels something else works better.

    * **Would you be available for quick questions via email, IRC, etc if any big design questions came
    up mid-sprint?**

    I am available on IRC or other for mid-week questions. I prefer IRC over email as my email gets bogged down.


    * With what frequency would you like to see progress demos?

    For progress demos, I would like to see us create a project schedule and we can put 
    demos/goals in that schedule. I don’t feel the need for a detailed project schedule,
     but I do feel a high-level schedule helps keep the team on track.

    * Would you have a preference on where / what hardware the web app would run during
     development and later for live demos?

    For the live demo, we most likely need to run on a server at MIT/LincolnLabs, but for development 
    purposes, we could use a server I have access to - likely a machine named barista.cs.pdx.edu.

    * For the Google watch concept, I believe you already mentioned this, but would you be
    providing the team with a watch for development if we evaluated the idea and decided to go for it?

    Yes, we have funds to purchase a couple watches for the team.


    * **You specified that the goal of the web app is to emulate a real-time ICU monitoring service.
     Would you also see any value in also having an analytic component for past historical data 
    (graphing trends of data that's streamed through in the past and such)?**
      * **My feeling is that the real-time aspect is what will really demonstrate the
     features of S-Store, and so running analysis on past data might not be a huge value
     add for the purpose of the project. I figured I'd ask, though!**

    Very good question. We are actually very interested in combining the streaming data 
    with historical data. As you allude to, we agree that pure analytics on the historical data 
    is not the best use case to demonstrate S-Store. However, we do believe a combination of historical 
    data, possibly with an analytical component is an excellent use case  **for S-Store.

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

##### Follow up Questions

    Carly – great questions. Here are my suggestions:

    Security: A lot of this will be dependent on the authentication methods that
    you design and implement. We certainly have some Engineers here that could 
    review the design and provide guidance in this area.

    Customizing for other companies: Our primary goal is to have this working for our
    company. The ability to work for other companies is an extremely low priority. 
    In fact it would be one of the first things cut if the scope of the project was too large.

    Meetings / Feedback: I would suggest that we meet at least once a week for a progress 
    review – we’re   flexible on the location, either PSU or our office – maybe we could rotate.
    A Skype video call is another option. Beyond that, we want to be highly available to you 
    for any questions you would like a quick response too. Email is probably best for that.

    Doug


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

<a name="inventory"/>
#### Inventory System by Nick O'Connor

* Basic concept
* Open source! Doesn’t necessarily have to be internal
* Multi-platform
* They are flexible on their workflow: they’ll adapt to what we build
* We’d have access to the team to ask questions
* In the beginning: pretty manual process
  * Open to actually scanning barcodes, QR codes, etc
* Mobile app: they will ask around office to figure out which platform
  * Responsive web
* We will be provided with servers
* Software they’ve looked at
  * Must run on Windows, bad
  * Can’t interact other than exporting / importing CSV
  * Can’t access over the web
* Wants hosted solution - web app
* Inventory needs for small business
* Managing physical inventory
* Accuratlly represent data particular to phyiscal inventory of an org
* Provide simple means to interface both at admin and transactional level
* Convert data to flat files for transfer/distribution
* Problems:
  * No centralized management
  * Inventory not managed. Some items recorded in various places.. need single source of truth for inventory
  * No standard operating procedure
    * Need standards for handling inventory and logging it
    * Need to provide good reasons to take action
  * Too many steps
    * Current processes are cumbersome. Make the thing lighweight, easy
  * These leads to errors, inefficiencies, stress
* Software solution:
  * Current software is too expensive, inflexible
  * Must be flexible, simple
* Requirements
  * Users: access control
  * Produces: unique id, name, description
  * Batch details: id, item id, produce id, date, job num, quantities
  * Product status: location, current quantity
  * Product transactions: users, dates, job numbs
  * Transactional history (important)
  * Historical transaction data
  * Application interface:
    * User adminL create users / manage perms
  * Product admin:
    * For users with write privs, add new products
    * For users with read only, view only
    * Batch creation: add x of y batches with z unique ids for batch
    * Transactions: basic add, subtract from inventory
* Optional: mobility
  * Mobile app for tracking stuff (add/subtract on smartphone)
* Scanning system
* Discuss scope



<a name="log"/>
#### Log Analysis by Conway
```
Log analysis
Many hundreds of Gigabytes of data
Web based / Mobile UI
Search
Consolidation and correlation
Drill down analysis
Consolidate logs from apache, tomcat
Search across them
correlate a transaction
Search on some key
Technologies suggested:
Apache, Linux, Tomcat, Java, Windows, Hadoop --- flexible tooling
We’d have access to *some* data
Maintenance: Conway devs take over
What do they want out of it?
Historical research
We had this transaction the other day that didn’t complete quite right - let’s go back and figure out what happened
IT focused product / support staff
How much development?
However much we want to do, build our own thing on top of open source
```

<a name="health"/>
#### System Health Dashboard by Conway
```
Avoid not knowing we’re on fire
Overview of application health
Simple, intuitive interface
Mobile accessible / app
Capability to determine app status
Conway has lots of monitoring tools currently
But not easy view into overall health
Nicer, cleaner than existing open source tools
Responsive design, very aesthetically pleasing
Possibly iOS
Issue with New Relic: it doesn’t understand how to monitor some legacy apps
Tech: Android, iOS 8, Razorflow, Java, HTML5
```

<a name="timecard"/>
#### Time Card App by Conway
```
Workers clocking in and clocking out
Web based interface
Allow a user to login and see their time
Mobile app
Display employee timecard view
Utilize Krono’s API
Same tech stack + Bootstrap
```

<a name="gerrit"/>
#### Gerrit Frontend Rewrite by Clark and Greg
```
Replacement Gerrit web client
What is Gerrit
Lots of real world users
Developed by Google for Android
Gerrit: review individual commits rather than whole branches in PRs’
Can’t get a single page diff of everything ← important
Hard to keep context - have to jump back and forth
Improve the actual review process through better UI
Gerrit uses patch sets: each a different commit
Only the last patch commit is merged
The workflow is good, but it’s not presented well
Comments
Gerrit treats CI comments as human comments
Noisy! They made some crappy JS to make a table
CI is different than humans! Make the distinction
What do you need to review to-do list
Here’s a list of stuff. Help your coworkers review it
Gerrit does this poorly right now
We want to see oldest reviews first
Gerrit has a rich query system, but it’s not presented well
Little awareness of related changes
Order dependent merges
Where am I in the stack? Do I need to go back and review something else first?
Need the higher level perspective
Vinz
Web client replacement using Garrit REST API
Build a web app that talks to Garrit: project from scratch! Cool!
Similar to Gertty
Modern JS application
No particular toolkit, just JS
Something that can be changed to accommodate user needs over time
Requirements
Replacement change screen
basic feature parity with existing screen
Commenting
Single page diff for all files
Diff between patchsets
Distinguish humans from robots
Dashboard(s)
Show users what needs review
Track important changes
Open source (Apache2)
Nice to haves
Commit message editor
Bug tracker integration
Interdiff (diff between diffs)
User editable dashboards
Whatever you find is useful while working on project
Use Gerrit to develop this project -> not GitHub 
```

<a name="time"/>
#### Android Time Management App by Wayne Haythorne

```
Decision Fatigue
Making decisions costs
Can’t get an Android app to capture “stuff” in an inbox
Go back and see what the thing was
Is it actionable?
Decision tree: no or yes
No: eliminate, incubate, or file away
Yes: create projects, multi-step or single step item
What’s the next action?
Less than 2 minutes: do it now
Otherwise delegate, take part yourself
Some do ASAP, some schedule later
Filters
Limiting criteria
What can I do?
What can I do in the time I have?
What do I have the energy to do?
Don’t talk about priority
Context is the real determiner of what you can do
Downtown? Do my shopping
Home? Do my homework
What’s my energy level?
Current best product: OmniFocus for iOS
Android only has Evernote
Limitations:
File centric rather than user centric
No support for the process itself
User needs discipline
Unnecessary navigation
Cognitive load on users
System breaks down when user relaxes discipline
Action filters don’t work
Singly rooted classification destroys context view
No integration of filters: user must construct “engage” view
Trust and reliability issues with web storage
No use of metadata
What I want to do, when I came up with it, when I did something
Collect this data and use it for coaching
Proposal: three buttons: Capture, Organize, Engage
Very visually based solution: see slides
Mechanics:
Free Google Play store app
Windows companion
APIS:
Google drive, tasks, keep
Evernote - great capture, published API, unusable file structure
Can’t record phone calls in Evernote
Extensions:
Location aware, collaboration support (delegation), automatic calendar connections, AI coaching (detect krufty tasks)
Everybody involved in free thing is partner in second one
Open source
Work out licensing for post open source
```

<a name="decision"/>

#### Real Estate Design App by Ursina Teuscher + Dan
```
Using knowledge and tools compressed into a simple webapp facilitated by real estate pro
Licensing: real estate has access to thing, trained to use
Both parties fill in relevant info about homes they’re considering
Several parties can work on a decision
Equivalent functionality as a decision table
Basic structure of options, criteria
Slideshow has tabs
Realtor places facts
Purchase takes own notes, uses subjective rating
Combine perceptions in aggregate
Everyone distributes 100 important points
Back end does math, figures out what houses are right
Matrix shape: options x criteria
Display this simply and elegantly
Don’t have to see it all at once
First rate criteria, then rate it
Like Turbotax style?
A progression: later you see facts
Later you see partner’s scores
Facilitate discussions
Useful for Realtors: adds values for their clients, reduce work for realtors themselves
Help keep track of things important to client
Realtor tab shows aggregate of client opinions
Maybe let Realtor demonstrate highlights of houses
Some things can be objectively presented (distances, facts)
Maybe used to rate Realtor (how often are rankings high)
Eventually, realtors use this as a service for clients
This matrix is generated every time clients come to a realtor
Custom built every time
Table begins empty, Realtor adds properties they think the clients would like
Can allow weighting for parties involved (you get double my weight)
Clients have individual accounts
Ideally, this should be executed as real estate only first, rather than general.
Licensing for the interface: IP: not much to be patented. Lots to sell here.
Very flexible in monetary compensation / funding
Estimate our teams effort, develop market rate, we could get money retroactively
Tech:
Web app you can login to everywhere (responsive)
Desktop first
We can figure out how best to translate needs - up to us
No strict rules on tech choices
Hosting modeling:
No plans yet. We’ll think about it.
No huge data traffic right away, but we’ll need to save user prefs and data
Software as a service - cloud hosted
```
<a name="vice"/>
#### ViceKeeper Retirement Savings app by Dan
```
ViceKeeper: spontaneous retirement savings
Help people spontaneously do things like save money
Not a natural thing for people to do
Attaching emotions to “vices”
In a bar, phone tries to badger you into not 
Understand personal financial decision history
11:00 PM = bad designs…
Mark things as personal vices
Automatically deduct things from checkings and put into retirement fund
Device location settings permissions / logical app pinging behavior
Avatar age progression interface
Ability for user to set time of dat, vice spending categories, contribution percentage
Mint, credit card software
Savings dashboard to comunicate progress
N2H - progress on dollar transfer from bank account direct to brokerage account IRA
Not actually expected of us...
```

