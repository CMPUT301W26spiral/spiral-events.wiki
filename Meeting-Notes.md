### February 25, 2026

Wow factor ideas: ai assistant, calendar view export with timezones, comment system with threads and reactions, map of nearby events (heatmap), carousal of nearby events, profiles with preferences (interest, availability), accessibility mode (adjusting color blind, larger font etc), messaging system between users, after pool is drawn give a confirmation page to be downloaded as a pdf. \-+  
→ Due (leave for) part 4

More work for part 4 \- some user stories will  be changed and added

Feedback for part 2:

* Probably after next wednesday to the weekend  
* For github backlog  
  *  nice to have labels outside so you don’t have to click into it  
  * Add the checkpoint (deadline) as a label  
* UI:   
  * Change colors for notifications for consistency.   
  * Could be more consistent with button colors.   
  * Incorporate lottery selection guidelines into profile  
* CRC cards: wouldve been nice to know inheritance in classes (for TA to see)

TA Advice: 

* Can change requirements and move to part 4 if needed  
* Get around 50%+ done  
* Prioritize entrant and organizer over admin  
* Update UI \- screenshot xml and put in figma  
* Also helpful for backlog: assign people

2\. Code Base of Prototype: decide on coding conventions together as a team:  
Snake\_case

3\. Code Documentation: Header comment above every file and before every function. Can do the minimum here (include args)  
4\. Test Cases: ideally 3: main flow, alternate flow, edge case. Really emphasize doing it for database class (firebase stuff). Can choose do either TDD or assign individuals to do test cases  
5\. OO Design: UML class diagrams. Can do it for what planning, but minimum do it for what is actually implemented. Can be messy, so include a note on the side. Can use AI to help. Best if 1-2 people do it  
8\. Sprint planning and Reviews: have meeting notes, agenda, upload to github wiki  
9\. Demonstration: complete or incomplete  
10: Tool use: create PRs. have a dev (testing branch) branch before merging to main. Each member has its own branch to feature their implementation. Git pull first. Make small commits as you go.  
Todo:

* Decide on assigning issues in Sunday’s meeting  
  * Focus on entrant and organizer right now  
* Figure out issue priority  
* Make a dev branch

### March 1, 2026

8\. Sprint Planning and Reviews: Maintain a record of what user stories are planned for each weekly sprint at its start, including who is to work on them. For each intermediate week, in the lab, have a sprint review with your TA mentor and all team members present to review the completed user stories.

### Assignments for halfway checkpoint (could be changed)

Judy

1. I want to be identified by my device, so that I don't have to use a username and password. Entrant  
2. I want to update information such as name, email and contact information on my profile Entrant   
3. I want to provide my personal information such as name, email and optional phone number in the app Entrant 

Madeline

1. set the system to sample a specified number of attendees to register for the event.Organizer   
2. draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation. \- Organizer 

Dammy, Koyinsola, Judy

1. I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app. \- Organizer (Just generate a QR code, can function later, Add a share button.)   
2. I want to set a registration period. \- Organizer  
3. to upload an event poster to the event details page to provide visual information to entrants. \-Organizer (Lets allow multiple images to be uploaded max of 4 if possible)  
4. to update an event poster to provide visual information to entrants. \- Organizer  
5. 

6. to view the list of entrants who joined my event waiting list \- Organizer \- KOYINSOLA   
7. \#34 View list of chosen entrants \- Organizer \- KOYINSOLA  
8. \#40 Optionally limit number of entrants on waiting list \- Organizer  \- KOYINSOLA

9. I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up. \- Entrant

Sean 

1. I want to be able to see a list of events that I can join the waiting list for \- Entrant  
2. I want to leave the waiting list for a specific event \- Entrant  
3. US 01.01.01 As an entrant, I want to join the waiting list for a specific event \- Entrant  
4. See total entrants on waiting list \- Entrant

Abdul

1. View event details by scanning QR code Entrant  
2. I want to be able to accept the invitation to register/sign up when chosen to participate in an event. Entrant  
3. I want to be able to sign up for an event from the event details. Entrant

Temi

1. I want to send a notification to all cancelled entrants \- Organizer  
2. \#37 Send notification to chosen entrants \- Organizer  
3. I want to receive notification of when I am not chosen on the app \- Entrant  
4. \#11 Opt out of receiving notifications \- Entrant

	

Goals:

1. Organizer can create event  
2. Entrants can join  
3. Organizer can sample  
4. Selected entrants are notified  
5. Selected entrants can accept

### March 4, 2026 \- Lab Meeting w/ TA

* Look into limiting calls with firebase  
* Set a time limit on when users are able to accept the invitation by (eg. for users who decline, up to the event date?)  
* Scrum meeting: meeting agenda, what we actually have and what's blocking us   
* Project lead: ? , dictating tasks , be in charge of the product backlog ,   
* Prioritize lottery system. Entrant and organizers  
* Get xml files ready to go

WOW Factor link : [https://ualberta-cmput301.github.io/projects/project\_problem\_descr.html](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)  
At the very bottom of the page .

Ideas:

* Create an event using voice input  
* Map of nearby events (add location for organizer)  
* Something related to AI/ML  
* Firebase filter for not allowed text/images 

### March 8, 2026

Present: Sean, Madeline, Judy, Temi, Koyinsola, Abdul  
Absent: Dammy

Sean  
Completed

* New class for device ID. used to make sure leave and join waitlist working properly  
* 

Working on:

* The biggest change was Event repository  
* Making PR to main branch

The biggest thing blocking was the firebase. My events page refresh

Madeline  
Completed:

* Made the lottery system

Working on:

* Connecting to event page  
* User declines

Issues

* How are users being stored in the database? 

Judy  
Completed

* Launch and register screen

Working on:

* Profile changes

Issues:

* Getting device id and passing it to other parts of application

Temi  
Completed:

* Connected to firebase  
* Finished Events

Working on:

* Need to enable the go button to take you to not selected, selected, and event details and add bottom Navbar.  
  


Abdul Haq  
Completed

* Scanning logic,connected to firebase

Working on:  
           The other user stories  
Issues:   
Need to test after qr generation pr.  
 	

Next meeting: Tuesday March 10 (finish user stories)

Demo 

- Next wed 5:00pm   
- Must be there to get your mark  
- Make a separate branch for what we are going to demo, she will only mark this branch, will take into consideration things we are working on after the deadline 

Prepare for project part 4 by 1\. Setting up backend firebase collections, 2\. Make all XML files

UML diagram: any Java classes we made, any methods. Dont need all getters and setters, can add a UML note instead (same for if there are a lot of inheritance arrows). Have to wait until most of source code is done

- Judy and Sean and Temi will start on UML 

Temi \- Notifications 

- Go button only on accept or reject invitation, not on canceled   
- Will make javadocs and test cases, will make the pr tonight   
- Change colours for notifications 

Koyinsola and Madeline 

- Ask dammy how his work is going because we need it to finish our parts   
- Check in with Abdul with what his progress is 

Assign someone to update the figma ui screens when code is mostly finished

1\. Replace all figma screens with screenshots of the app \- 1 person

2\. Finish uml diagram with all classes (note: code needs to be mainly finished, but do what we can for now) \- 1 person

3\. Add all unit tests (most are missing except for from Judy, Madeline and Temi) and javadocs \- 1 person

4\. Overall UI refinement \- 1 person

5\. Finish rest of user stories & bug fixing \- Madeline, Koyinsola, Abdul

6\. Update backlogs 

Annoying things   
Can we have an order for how the events are displayed in My Events (not homepage)? Not sure how we want to do that, i know for Organizer Events i want the most recently created event at the top, same with home page   
Check for max entrants \- actually make it so that people can’t go over the max entrants, display the correct open spots in all the details pages   
Caching information so that it doesn’t have to load the information from firestore all the time   
Make sure notifications settings actually work? 

### March 18, 2026

Add multiplicities, change UML notes to be consistent