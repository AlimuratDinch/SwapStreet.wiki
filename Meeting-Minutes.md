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
1h 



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
1h 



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
1h 

