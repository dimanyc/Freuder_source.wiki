# Freuder v2.0.1
![Freuder Logo](https://raw.githubusercontent.com/dimanyc/Freuder_v2.0.1/master/app/assets/images/freuder-logo.png)

## About:
Freuder parses user's timeline Tweets and allows filtration of messages based on specified keywords (see `User / Flow` below). This is my first app. I plan to use it as a demo to help me find internship opportunities. Any feedback and comments is highly appreciated. 

## Use / Flow:
#### Initial load:
Upon the initial load, user is prompted to connect to their Twitter account (via <tt>Twitter OAuth</tt> and <tt>Twitter API Gem</tt>). Once the connection is established, the app pulls user info and appends the params to the <tt>Users</tt> table. 
#### Pulling the Twitter Timeline:
To pull the timeline, user can click on the "Refresh" button, located on the upper right part of the "All Messages" tab pane. 

![Refresh Button](https://raw.githubusercontent.com/dimanyc/Freuder_v2.0.1/master/app/assets/images/refresh-button-git.jpg)

#### Creating a filter:
To create a filter,

1. Press "Create Tag" on the left and enter your name and "slips". _" Slips" are keywords you want to search by. Once done, press "Create Tag". _
2. Head over to your message feed, and choose "Filtered Messages" tab. 
3. Press "Filter Message"

![Filter Messages Button](https://raw.githubusercontent.com/dimanyc/Freuder_v2.0.1/master/app/assets/images/filter-messages-button-git.jpg)

#### Sending a Tweet:

Freuder also lets you send your tweets, via "New Tweet" tab. Just click on the tab, and enter your tweet text as you normally would, using your Twitter profile page. All characters, links and hashtags are allowed, but will not be hyperlinked and / or highlighted. 
 








#### Specs: