# React Component Hierarchy

## Components:
* Root
* * Navbar & Footer (access to _session_ and _user_)
* * Main Page (access to _group_, _event_, _user_)
* * * Group Show (access to _group_ and _event_)
* * * Event Show (access to _group_ and _event_)
* * * Calendar (access to _group_ and _event_)




***
# Pages
### NavBar --Displayed on all pages
* Logo link to home
* Session buttons (login/signup || create meetup/profile pick with drop-down for -> settings, logout)
***
### Session Form
* Signup with Facebook or Google or email (this can be a popup depending on current address, but will lead to a redirect) 
* Login with Facebook or Google or email (this is always a redirect)
***
### Initial Landing Page

* Meetup themes/interests
* Upcoming Meetups
* Explore themes
* -> Search with filters for distance and location
* -> Sort by groups or view calendar   

***
### Logged In User Landing Page

* List of meetups sorted (**bonus material:** recommended, active, newest, member count, closest)
* -> Search with filters for distance and location
* -> Sort by groups or view calendar   

***
### Meetup Group View
* Info (about/join/pic)
* Members
* Photos
* Events (with link to display all)
***
### Meetup Event View
* Info (pic/location+date+time/attending option/
* Attendees
* Host (pic and link to profile)
***
### Meetup Calendar View
* Displayed calendar with links to events
* Join Option (depending on user login and session)
***
### Create Meetup
* Form for meetup info (location, theme, name, bio, 
***
### Footer --Displayed on all pages
* Logout
* Create Meetup (same link as in navbar)
* Site directory (will probably be a link to personal GitHub and LinkedIn)