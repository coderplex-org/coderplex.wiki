Welcome to the coderplex wiki! Here we will maintain the user stories for our website and the various versions we will be releasing in from this point forward. 

## Landing page (root - coderplex.org) : 
- Coderplex logo and navbar (Learn, Events, Space, Members, Projects, Jobs, Notifications, Login). No borders, all floating 
- Coderplex banner, with white empty space around. No borders
- Description of Coderplex, problem statement and our mission
- Summary of our activities (open source curriculums, hackerspace, meetups, coding competitions and hackathons, recruitment)
- Our social media (Facebook group, YouTube channel, Chatroom, Medium publication)
- Sign up/Register (GitHub/LinkedIn)

## Learn page (coderplex.org/learn): 
- Grid of technologies (Web dev, Mobile dev, Computer Science, Data Science, Artificial Intelligence, Programming Languages)
- Clicking on each grid item shows either more sub-options or takes you to the curriculum
### Curriculum Page : 
simple document reader, displaying the curriculum which is a markdown file. 

## Events (coderplex.org/events) : 
- View of all our upcoming and past events (meetups, coding competitions, hackathons etc)
- Ability for admin to add events from the site itself 
### CMS Details :
- Event title 
- Image (should have a default and admin should be able to upload new image)
- Date / Time
- Location 
- Event description

## Space (coderplex.org/space) : 
- Illustration of offline co-learning spaces 
- Description and activities
- Pictures from the space
- Membership options
- Hacker School details, application form
- Members with @hacker role should have different experience, access to members only features

## Members - admin only feature for now (coderplex.org/members)  :
- Search option, with ability to filter based on labels (technologies, experience, currently looking for work or open source or just pair programmer)
- List of all of our members, in a gridview with summary of bio
- Clicking any member takes to their profile (public)
### Profile (coderplex.org/username): 
#### Head
- Profile Pic (left side)
- Bio (right side)
- Currently looking for work or not (right side)
- Social media (Discord (coderplex server) nickname, GitHub, LinkedIn, Facebook, Twitter)
#### Body 
- Technologies (comfortable with)
- Technologies (Interested in)
- Past Projects

## Projects Page (coderplex.org/projects) : 
- Description of projects page (Open source projects by our community members)
- Search feature to search for projects based on tech
- Submit button, to submit new projects
- Ask link to GitHub repo, pull data from that
- Grid display of projects, with name, description, tags for technologies used and link to the github repo
### Required data : 
- Project name
- Description
- Topics/technologies used
- Contributors

## Jobs Board (coderplex.org/jobs) : 
- Search/filter feature to find jobs based on technologies and type of work
- Post button, takes to page where anyone (devs with github login or employers with linkedin login) can post a new job -
### Details 
- Title (Shouldn’t be that lengthy, while still being descriptive enough) 
- Company
- Type of work (Full time, part time, consulting, freelance, on-site, remote)
- Description of company and the work
- Salary range
- Submit option
- Grid of all job openings, sorted by latest submissions and interest (click rate). Show title, description and pay range
- Clicking on any opening open a new window or page, where devs can apply for the opening 

## Notification (coderplex.org/notifications): 
- We’ll need a notification view in the navbar, and it’s own page to show all notifications. 
- Users should see notifications for upcoming events, events they have RSVP’d for, any general announcements or updates, updates from the job postings they have made or have applied for etc. 

## Login / Register (coderplex.org/login): 
- We will only use OAuth, and won't maintain any passwords ourselves. 
- GitHub sign up for developers
- LinkedIn sign up for employers
### Details required 
- Name *
- Profile Pic *
- Email *
- Contact number (optional)
- Short Bio *
- Currently working or not. If yes, company name (optional). If no, then ask to enable option to show that they are looking for work. *
- Social media links (GitHub, Facebook, Twitter, LinkedIn, CodePen)
- Technologies (familiar with)
- Technologies (interested in) *
- Link to project's (source code or hosted)
- Each project addition will require extra details (provided in the /projects section above)
- Discord (coderplex server) username (Link to join, if they haven’t yet)
- If user is not logged in, show login / register popup (show popup whenever they try to do anything that requires profile/login)
- Curriculum's they enroll into should show up on member's profiles