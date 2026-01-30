# Meeting #1: Projects Discussion (13-08-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Jainam Shah, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi

### Meeting Agenda
1. First get-to-know with all team members
2. Brainstorming of possible capstone project ideas

### Meeting Discussion
1. Project Idea: Clothing Marketplace
Web and mobile platform for buying and selling clothes (focus on refurbished and second-hand items?)
Sellers can list items with photos, descriptions and condition ratings
Buyers can browse collections (winter, summer, party, modern)
The platform includes a virtual try-on feature that uses AI to show how the clothing would look on the user’s body, based on uploaded photos or measurements.
Provides personalized style recommendations to the current weather, upcoming season (e.g., autumn, summer), and user preferences.
Very good foundation from which we can build more complex systems/features
2. Project Idea: Skin disease detection
who here has done a machine learning or AI or deep learning or something related? Me and @Alimurat Dinchdonmez have a friend who works for a dermatologist who said she needs to create a project where she'll be able to predict if a patient has some sort of disease. If we accept we're gonna get help from like other people that work for her and people from McGill since she works there as a researcher basically.
3. Project Idea: Roomate Finder & Living Setup Planner
Help people find compatible roomates and plan living arragements in detail before moving in together
Profile customization: Lifesetyle preferences (cleanliness, noise tolerance, schedules)
Interests and hobbies
Budget and location preferences
Scores compatibility based on lifestyle and interests
Suggested top potential matches
Virtual apartment/room layout design
Furniture placement planning
Shared expense and bill tracking setup
House rules agreement templates
In-app chat and video call for interviews?
4. Project Idea: Voice-Controlled Web Browser
Display only raw HTML content, removing ads, trackers and unnecessary visual elements
Customizable accessibility settings to control how much content and formatting is displayed
Full voice command support for navigation (open links, search, copy, paste)
Designed for distraction free-browsing, faster load times (so not an extension) and better accessibility for visually impaired users
Optional: reading mode with simplified text layout?
Adding AI to help us understand what we just read / explain it / answer questions about it
5. Project Idea: Barber Meeting Schedule
Appointment Scheduling Application with features to reschedule and cancel
Availabilities added functionality for barbers
Integration with Google and Apple Calendar
Notifications and Reminders for appointments

Final Result after a vote: Clothing Marketplace

### Length
1h 

# Meeting #2: Projects Discussion (10-09-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Jainam Shah, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi

### Meeting Agenda
1. Outline the core functionalities we expect to have done by iteration #1 and iteration #2. The prof mentions many times we must FAIL EARLY, so high value features such as the AI visual Try-on must be attempted first as it is High value and High risk. If it fails we must pivot now or lose a lot of grades. We need to write the Github Issues ( user stories ) as well as set up the milestones as directed by the prof.
2. Outline what languages/frameworks we will use as well as what each of our strengths are. Work is divided by feature so everyone is expected to be able to write frontend and backend code and so everyone must agree on the languages chosen. 
3. Outline how we will document our work. Before coding to save on time and mistakes, we will document an analysis of what we plan to code using diagrams and descriptions. It doesn't need to be extremely detailed but you should outline how you will accomplish the feature, if you are adding dependencies, possible security threats , etc. I will look into creating a template we can use for these. ( For these  analysis docs please avoid using AI when writing, but feel free to consult it for design choices ). 
4. Division of tasks. Once we have a good equal understanding of what needs to be done, we will divide the tasks amongst ourselves as iteration #1 is approaching Sept. 29th.

### Meeting Discussions/Notes
- Project architecture
- Reviewing GitHub setup 
- Container/Docker talks
- Discussion about specific tasks (try-on, bidding, chat, listing, authentication)
- Epics, User stories, sub-tasks
- Databases
- Tech stack
- Personas, UI mockups, wireframes, user journey, prototype USE OF FIGMA
- Diagrams (domain model, sequence model, use case) & Schemas
- Identity of the project
- Research/survey for features/likeliness of the application for the potential users + analyzing threads/posts of existing similar apps
- How to create PRs + summaries and >2 reviewers
- CI/CD pipeline
- Unit testing (Jest) + System Test (Maestro)
- Usability Testing (microsoft clarity)
- Framework research for implementation
- Tags on GitHub repo
- Team separation: AI team (Jainam, Evan, Azmi), Frontend Focus (Marc, Joseph), Backend Focus (Nek)
- Risks assignment

### Length
2h 



# Meeting #3: Projects Discussion (17-09-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Jainam Shah, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi

### Meeting Agenda
1. Are we making a mobile app version at some point?
2. Smart recommendation using AI (??)
3. User story points
4. Go down the list of what each of us is doing to show their progress and share any problems they may have.,
5. Risk assessment for current User Stories,
6. Planning poker for current user stories,
7. Discuss what needs to be done for next week
8. Frontend and Backend need their own code analyzer and formatters for consistency and catching problems before PR ( IMPORTANT: used in industry ) 
9. Decide on a backend framework

### Meeting Discussion/Notes
- Stable Diffusion for AI (Virtual Try-on on KingAI)
- Server options (AWS?)
- Use Concordia's HPC for AI training https://www.concordia.ca/ginacody/aits/speed.html
- Stick to webapp
- Scrape social media for training model predicting purchase patterns among users
- User adds items to cart > view cart > get access to AI tryout feature
- Use human presents as subjects of dressing
- Human moderation for uploading images when selling products
- Separate AI services from other services using a microservice approach?
- Use epics
- Develop prototype in Iteration 1

### Length
1h30mins 



# Meeting #4: Projects Discussion (24-09-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi

### Meeting Agenda
1. DEFINE EVERYONES TASKS FOR ITERATION 1 ( PLANNING POKER )
2. Decide on the "PERFECT" template for US/Epics/substories/ etc...
3. Assign features to each iteration (milestone),
4. Estimation of the times of all subtasks in every task,
5. We need to describe our personal contributions for each iteration and release. Write contributions in tags? Otherwise we can get zero,
6. Iteration 1 due September 29, how to submit?
7. Finish the README before the first iteration ends,
8. Planning poker ([https://planningpokeronline.com/),](https://planningpokeronline.com/))
9. Identify and split tasks.

### Meeting Discussion/Notes
High-Priority Tasks
- Iteration Release Notes → [GitHub Structure, Wiki, Documentation, and Release Notes](https://docs.google.com/document/d/1WJWT9FgzDdGfTkwg4IEHkhPaIbT--9aDBO27k6xzBvo/edit?tab=t.0#heading=h.gaabgxrt1jdc)
- Add Contributions Tab to PR Template
- CI/CD, CodeCov, Unit Testing, SonarQube setup
- Add User Ratings to Domain Model (William)

Iteration Plan
Iteration 1
- CI/CD Setup → Alimur, Ali
- CodeCov Setup → Ryad, Bulat
- SonarQube Setup → Alimur, Ali
- Update README → Marc
- Fix Dockerfile (frontend, add hot reload) → William
- Complete User Stories / Epics → Azmi, Ryad, William
- Release Notes → Everyone

Iteration 2
- Backend Initialization → Nektarios
- US-1 (1–3) → TBD
- US-2 (1–3) → Nektarios
- US-3 → Joseph
- US-10 (1–7) → Azmi, Ali
- Landing Page → Marc

Wiki Tasks
- Meeting Minutes → Jainam
- Risks → Marc
- User Consent & End-User License Agreement (EULA) → Ali
- Legal & Ethical Issues → William
- Economic Considerations → Marc
- Budget → Ali
- Personas → Joseph
- Diversity Statement → Joseph
- Overall Architecture & Class Diagrams → Nektarios, William, Evan
- Infrastructure & Tools → Nektarios
- Naming Conventions → Alimur, William
- Testing Plan & Continuous Integration → Alimur, Ryad
- Security → Bulat
- Performance → Ryad
- Deployment Plan & Infrastructure → Nektarios
- Missing Knowledge & Independent Learning → Azmi, Evan

### Length
1h30mins 

# Meeting #5: Project Discussion (01-10-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- Quick retrospective review of what we did well and what we did wrong last iteration. (15 min)
- Iteration 2: what we expect to accomplish, further division of tasks ( 25 min )
- Iteration 3: soft planning, just what features we expect to be done ( what iteration 2 will lead into ) ( 20 min )
- Adding the backend finally please (yes ? 1min : 20min)
- Review Repo Setup checklist (5 min)


### Meeting Discussion/Notes
- Avoid long pull requests, review asap,
- Timebox topics during meetings,
- Cheat sheet for commands,
- Delete branches,
- Fix Dockerfile (William),
- Items (Front and backend) (William),
- Nek (users, login),
- Backend support, session tokens (Evan, Jainam),
- Search (Joseph),
- US-10 (Azmi, Ali),
- Landing Page (Marc),
- Unit testing (Ali, Unit Testing),
- Maestro (Ryad could help US-10?).

### Length
1h30mins 

# Meeting #6: Project Discussion (08-10-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- [Very Important] Review PRs FAST (author: Mysterious man, Vraiment pas Azmi...)
- Each person progress in the past week,
- Meeting Oct. 9 with prof 2:30-2:45
- Where/how do we store sellers' pfp, banner, etc..

### Meeting Discussion/Notes
- PRs REVIEWING FASTER AND MORE
- SonarQube discussion (to be integrated this iteration)
- Testing Bugs / Fixes
- Initialization of the seller page (frontend focus, no connection to backend)
- Document more meetings, not only weekly meetings
- Fixing Docker issues for everyone
- Backend progression (starting auth, overall user flow, tokens/sessions, different databases and their functionalities, etc.)
- Maestro inclusion
- Images storage in database (URLs, binary)

### Length
1h30mins 

# Meeting #7 (15-10-2025):
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- Virtual AI Try-On Feature UPDATE ( Jainam ) ( 30min )
- Iteration 2 retrospective review
- Stand-up ( mention what you are working on, see if anyone is blocked )

### Meeting Discussion/Notes
- AI features: which API to choose - cheaper?
- Business models: particular number of try-ons per user based on their usage and buying of clothes, premium subscription Environment impact: waste and impact on environment, our purpose in hypocrisy.
- Talk about environmental impact
- Personalized recommendation -> based on seasons, clothing styles, etc., Business model -> ads before virtual try-on, service fees?
- Trying out virtual try on with cp-vton and min.io
- Business model (extra) -> more tokens included in premium users, possibility to also buy ONLY tokens if you dont want to pay for premium?
- Tasks per iteration for every person?
- Issue with Windows/Mac for changes appearing and not able to run with Docker for reviews - let one person using each OS try it out. 
- Issue description - good practice is to populate all the fields, add a description and acceptance criteria, and assign people.

### Length
1h30mins 

# Meeting #8 (22-10-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- Onboard Amr
- Mention what were working on, any blockers ( lets keep it short we all have midterms)

### Meeting Discussion/Notes
- Meeting Cancelled for Midterm 
### Length
1h

# Meeting #9 (29-10-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- Retrospective Iteration 3 (20 min)
- Backend Code Coverage Issue (10 min)
- Release 1 (Marc, 30 minutes):
- Frontend toggle
- Professor Expectations
- PRs: specific line + quality + discussion
- USs 15:50-25:00 (+ story points) || 32:32 → Wiki Acceptance Tests 390 || 34:34-35:40 → Estimations || User Data (Marc) + feature data tracking 40:55-42:30 (later Releases) || App User Logs (how your system is being used, Microsoft Clarity?) ||  Tie individual [TASK] to actual US 

### Meeting Discussion/Notes
- Nek -> Refactor and clean project root code/bloat, add auth to frontend, Photobucket
- Bug: William's environment doesn't work
- Add estimates to each subtask in task breakdown
- Add story points for each task if missing

### Length
1h

# Meeting #10 (05-11-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- Discuss Release 1

### Meeting Discussion/Notes
- New When2Meet for reschedule meeting
- Mitigation of risks: AI
- Graphs, compare AIs on performance, quality, price.
- Demo Video
- Sunday record video 3pm
- Add more design docs ( Attach to user stories/tasks )
- MAKE SURE ALL TASKS ARE LINKED TO A USER STORY
- Add all User Stories to Backlog.
- MAKE SURE ALL USER STORIES/TASKS ARE FILLED IN PROPERLY
- Deployment figure it out 
- Add backend Auth Diagram
- EULA needs to be fixed - AI slop
- Look into failed to fetch
- Refactor- Clean up extra code garbage in root
- Fix board for next iteration 

### PRESENTATION DIVISION OF WORK: 
- 5-minute product demo: Joseph,
- Introduction: Alimurat,
- Description of problem and domain: Marc,
- Major Features: Marc,
- Deployment and User Feedback: Nek + Marc,
- Continued/Future rollout: Nek,
- Economics: Marc,
- Societal Risks & mitigations: William,
- Equity & Diversity: Azmi,
- Planning & Cost: Jainam,
- Architecture & Domain Diagrams: Evan, Nektarios
- Justification for frameworks and libraries: Bulat,
- Engineering tools: Bulat,
- Testing & Validation: Ryad,
- Readme & other documentation: Marc,
- Code walkthrough: Nek & Jainam & Ryad,
- Top 5 most files: Nek & Jainam,
- Top 5 tests: Ryad

### Length
2h

# Meeting #11 (13-11-2025)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- Major refactors needed for better consistency ( for both frontend and backend). Possibility to implement a react component library for consistency and speeding up development.
- Disconnect between frontend and backend ( lack of cohesion, inconsistent models )
- ERD Diagram needs to be created , single source of truth for frontend/backend development.

### Meeting Discussion/Notes
- Issue in backend, inconsistency in frontend and backend
- Use annotations for tables 
- Set rules to follow for code consistency 
- Implementing react component library? - to speed up development and give the app a consistent look (ex [ui.shadcn.com](http://ui.shadcn.com/) — OR — [Radix-ui.com](http://radix-ui.com/))
- Alternatively we build all the components ourselves and implement design patterns 
- Refactor the backend to match domain model
- Need to generate ERD 
- Backend replicates ERD and frontend refers to ERD for expected return from calls 
- Buddy up backend and front end teams of 2-3 to improve communication. Ensures members are all fully aware of requirements.
- Profile: Aliz & William: Tie profile to auth users, Add missing fields from diagram spec
- Virtual Try on (Closet): Marc & Jainam
- Create Listing: Azmi & Joseph: Update model to match diagram
- Search & Filter: Evan & Joseph
- Wishlist: Bulat & Alimurat
- CI/CD: Alimurat 
- ER diagram: Nek, Jainam, William
- Playwright testing scripts: Ryad
- Auth: Nek: Email service, Secure cookies
Refactor Auth, 
Access token react storage
- US 25.5: Amir 
 

- Add names as assignees to epics & sub user stories 
- If we have time later on after major features are completed, we can consider implementing shipping (outsourced or similar idea)
- For now we stick to a chat where when an agreement is reached we facilitate setting up a meetup time and place. 
- Move future meetings to 6:15pm 
- When seller logs in, request location and tie it into the listings they create so that when we search, the results appear within a location radius
- General area based on city
- Filtering browse page by location 
- TBD on if we use Zip/postal code instead of general city.

### Length
2h

# Meeting #12 (19-11-2025)
### Attendees:
William Charron-Boyle, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah, Ali Zedan

### Meeting Agenda
- Discuss Team Progress for all feature sub teams 
- Discuss iteration 5

### Meeting Discussion/Notes
Discussing progress per feature group
- Aliz and William: Profile - In Progress: Focusing on end of semester
- Marc & jainam: Ai try on - Access tokens issues with minio, URLs working perfectly, In Progress: finalizing Landing page, in progress: Closet frontend
- Azmi & Joseph: Create Listing, Models updating handed to backend, In progress: create listing, Blocked by models refactoring
- Nek, Jainam, William: ERD, Done: ERD, Add Task to refactor models based on ERD, In Progress: Implement bit vector for material in database 
- Joseph & Evan: Filtering & Searching, Blocked by models refactoring, Update tasks to blocked once refactor models task is created 
- Bulat & Alimurat: Wishlist, Done: Backend, In progress: frontend
- Alimurat: CI/CD - TBD
- Ryad: playwright testing scripts - In progress: Adding the responsively tests 
- Nek: Auth, Done: Refactor auth, Done: Access token react storage, In progress: Email service, In progress: Secure cookies, Need to use reverse proxy, In progress: Deployment 2
- Amir: US25.5 - TBD
- Joseph: Browse - Blocked: by models refactor; Update cards to fetch & display location 

### Length
1h

# Meeting #13 (26-11-2025)
### Attendees:
N/A

### Meeting Agenda
- Cancelled due to finals

### Meeting Discussion/Notes
- Cancelled due to finals

# Meeting #14 (3-12-2025)
### Attendees:
N/A

### Meeting Agenda
- Cancelled due to finals

### Meeting Discussion/Notes
- Cancelled due to finals

# Meeting #15 (12-12-2025)
### Attendees:
N/A

### Meeting Agenda
- Cancelled due to finals

### Meeting Discussion/Notes
- Cancelled due to finals

# Meeting #16 (12-01-2026)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- SSR VS CSR ( server side rendering vs client side ) for release 2?

### Meeting Discussion/Notes
- Display images from backend in browsing “tie it together” → Nek
- Pagination, search, filtering → Evan, Joseph,
- View individual listing (focus) → Marc
- Seed backend with listings (~100) → Azmi
- Create listing → Bulat
- Chatting system → Nek, William, Jainam, Marc  { Signal R -> Release 2 only simple text messaging } { William adjust tables } 
- Validations logic with cicd → Alimurat 
- End2End testing (playwright) → Ryad

# Meeting #17 (19-01-2026)
### Attendees:
Alimurat Dinchdonmez, Bulat Abdullin, William Charron-Boyle, Ryad Alla, Evan Teboul, Marc-Yves Malchev, Joseph Aladas, Nektarios Zampetoulakis, Azmi Abidi, Jainam Shah

### Meeting Agenda
- Standup

### Meeting Discussion/Notes
- Create test containers to test database operations
- Use test containers over in-memory database
- Create independent components for search bar, and other browse elements. Restructure frontend, let's remove the organization in terms of buyer and seller and make it uniform
- Profile page is broken, fix it fix it fix it fix it fix it fix it fix it fix it 
- AI key will expire, someone needs to make a Google account,
- Add carousel for items,
- MAKE THE REPO PRIVATE
- Description and title/name should not be null for listings, create and deleting listing, users must have verified email to create listing, add sold flag -> Evan
- Finalize CRUD operations for chatting, backend -> William
- Chatting frontend -> Marc



