# Objective
The objective of this document is to list the user stories needed for application development. A user story is a short description in business terms from the perspective of the end user.

## Format
* Code and name: correlative code and name of the user story, starting at US01. 
* Description: description of the user story, always starting with As a [user], I wish to [do action] to be able to [reach objective].
* Acceptance criteria: specifying how the user story should act according to certain scenarios: When I [do this] I should [have this result]. 
* Design: user story wireframes or mockups 
* Customer acceptance: customer compliance shown by adding [OK] to the user story

# User Stories

## US01: “Hello world!”
As a user that’s interacting with the bot for the first time, I wish to introduce myself to the bot to get to know its features, let it know who I am and what my accounts on all of the company’s integrations are.

### Acceptance criteria
* When I message the bot for the first time in my Slack team, I should be able to see a general summary of the bot’s key features in plain, simple English.
* When I message the bot, I should receive messages with my first name or a nickname that I’ve given it.
* When I message the bot for the first time in my Slack team, I should be offered to start setting up the user identification information needed for Trello, Hubstaff, etc.

### Design

```
User: [greeting or help message]
Bot [PM]: Hey, there! Here are a few things I can do for you that I think are pretty neat. :wink:
* Sample
* Commands
* Go
* Here
// Separate message, only if user is new.
Bot [PM]: Oh, hey, do you have a minute? I need some info on who you are on Trello, Hubstaff and some other places. Is that alright? 
```

## US02: Plain English Interaction
As a normal Slack user, I wish to interact with the bot in plain English to be able to access its features.

### Acceptance criteria
* When I message or mention the bot with a command, I should be able to execute a command without having to repeat myself.
* When I reply to the bot after I’ve been asked a question, I should be able to respond naturally, without having to say something specific. 
* When I execute a command that requires multiple steps of a conversation in a channel, I should receive a mention when the bot replies to what I’ve said.
* When I execute a command in a private message, I should not receive a mention from the bot.

### Design

```
@daniel: hey @bot give me a hubstaff report
@bot: [provides hubstaff report]
@bot: Hey, @daniel, would you like me to award points for this report?
@daniel: sure
@bot: Awesome! @deiby has been given points for his hard work today. :smile:
```

## US03: Points System
As a normal Slack user, I wish to give out points to users to be able to reward them for their help.

### Acceptance criteria
* When I add a predetermined emoji next to another user’s name in chat, I should be able to award points to a another user.
* When I add a predetermined emoji next to multiple usernames, I should be able to award each of them with a point from my reserve.
* When I have given out a certain number of points a day, I should not be able to award more. 
* When I message the bot privately with an idea for a reward, I should be able to add an award through a short conversation for other users to redeem it.
* When I ask for a leaderboard, I should be able to see a list of users and how many points they’ve been awarded.

### Design
```
@daniel: thanks for your help, @kattya! :pisco:
@bot [PM @daniel]: You just gave @kattya some :pisco:! You have 4 more shots to give out today.
@bot [PM @kattya]: @daniel just gave you some :pisco:! Enjoy it! :wink:

@daniel: @bot points leaderboard 
@bot: Here’s the points leaderboard so far:
Kattya - 3
Deiby - 2
Moises - 1 

// @moises already gave out the maximum amount of points today
@moises: @daniel mafia :pisco:
@bot [PM @moises]: You’re out of :pisco:! Wait until tomorrow to give out some more. :grin:
```

## US04: Command Permissions System
As a bot administrator, I wish to change the settings the bot has for a channel to be able to enable or disable specific features from a channel.

### Acceptance criteria
* When I message the bot to configure settings for a channel, I should recieve a PM with further instructions.
* When I message the bot privately to configure channel settings, I should be able to use #channel-names to view and manage settings for them.
* When I try to execute commands that have been in a channel, I should receive a message saying that that specific module has been disabled in that channel.

### Design
```
// This channel, #coding has the ‘fun’ module disabled.
// The ‘fun’ module has a command called ‘spotify me’.
@daniel: @bot spotify me ghost mystery skulls
@bot [PM @daniel]: Sorry, I can’t do that in #coding. The ‘fun’ module has been disabled there.
```

## US05: User Identification System
As a normal Slack user, I wish to tell the bot my different social media and integration accounts to be able to get statistics from everything I do on those accounts.
	
### Acceptance criteria
* When I message the bot to configure my information, I should recieve a PM with further instructions.
* When I want to change my information, I should be able to simply PM the bot to start a conversation to begin editing my info.

### Design
```
@daniel: @bot [information trigger]
@bot [PM @daniel]: Hey, @daniel! Do want to see what I know about you, or do you want to edit what I know about you? 
`view` or `edit`
@daniel [PM]: view
@bot [PM]: Okay, here’s what I know about you.
Name: Daniel Gallegos, but you said that you prefer I call you “taco”.
Email: daniel@devacademy.la
Slack: Daniel Gallegos [@daniel]
Trello: thattacoguy
Hubstaff: Daniel Gallegos 
Twitter: Daniel (taco) [@that_taco_guy]
Facebook: Daniel Alejandro Gallegos [daniel.a.gallegos]
```

## US06: Other Slack Integration Interactions
As a normal Slack user, I wish to have the bot interact with the other installed to be able to get statistics and information on them.
	
### Acceptance criteria
* When I make a Travis test error, I should be able to see how many times I’ve made it error. 
* When I have a daily streak of checking in with Howdy, I should be able to redeem points for my attendance.
* When I miss a check in with Howdy, I should be reminded that I need to check in manually.

### Design
```
@travis-ci: Build #69 (e7a02e4) of app@master by Moisés Ñañez errored in 1 min 3 seconds
@bot: Hey, @moises, that’s the fifth time you’ve errored a build this week! :worried:

@howdy: [gives check in report]
	People who didn’t check in:
	@erick
@kely
@javier
@bot: Hey, @erick, @kely and @javier, you should check in manually since you didn’t check in with @howdy. 
Also, @kely, you’ve lost your five day streak. :disappointed:
```

## US07: Documentation
As a developer, I wish to have extensive, well written documentation to be able to write new scripts and add custom functionality to the bot.
	
### Acceptance criteria
* When I open the bot’s GitHub page, I should be able to easily access documentation.
* When I read the documentation, I should be able to see examples of code along with simple, easy to understand documentation.
* When I open up any code file, I should be able to read it easily and be able to see inline integration.

### Design
```
# Title
## Subtitle
Quick description

\`\`\`
Example
\`\`\`

Further explanation
```
