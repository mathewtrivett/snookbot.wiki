### Check in

#### Snookbot checkin script

> { Greeting } {name}, { how are you feeling? | are you ok? }
+ "sunny" : 🌞,
+ "a little sunny": 🌥,
+ "cloudy": ☁️,
+ "foggy": 🌫,
+ "rainy": 🌧,
+ "stormy": ⛈

If you choose rainy or stormy, then @snookbot will ask:

> "Sorry to hear you're having a spot of bad weather. Would you like me to let your Snook buddy know?"
+ Sure, Yep, yes
+ No, Nope, nah
+ Let @name know

If Yes @snookbot will private message your snook buddy:
> Looks like {name} is having a { rainy | stormy } day today, maybe check the weather with them in an hour or so? Perhaps its just a shower.

If No:
> Oh well looks like sun is on the horizon, let's hope these clouds blows over soon.

If let @name know:
Will message @name instead of your Snook buddy.

If you have more than a few consecutive stormy or rainy days, then @snookbot will message your line manager.

> { name } has had { X } stormy days out of the past two weeks. Perhaps book in some time with them to see they are ok?
> { name } has had { X } rainy days in a row this last week. Perhaps book in some time with them to see they are ok?

> Are you interruptable this morning?
+ Yes, yup, sure
+ No, nah, no

> How about this afternoon?
+ Yes, yup, sure
+ No, nah, no

This will output: 
{ This morning | In the afternoon | All day (if both yes)| Not today (if both no) }

> Where are you going to be today?
Free text response

> What are you working on today?
Free text response

> What are you thinking about today?
Free text response

------
**Scenario: @snookbot checks in with you**

+ Given it's a working day
+ When you log into Slack
+ And this is the first time you've stayed active for more than 15 minutes today
+ Then @snookbot will check in with you in a DM

**Scenario: You check in with @snookbot**

+ Given you want to update your status with @snookbot and the team
+ When you DM or @mention snookbot and say "Just checking in", use the phrases "checking in", "checkin" or "check in"
+ Then @snookbot will run the checkin script


**Scenario: The end of the day**

+ Given its the end of the day
+ Then @snookbot will clear all statuses and set up for the next day


**Scenario: You havn't checked in today (you're on holiday or not logged in)**

+ Given you havn't checked in today
+ Then @snookbot won't store any data for you


## Interruptable

**Scenario: Finding out who is interruptable today**

+ Given you want to find out who is interruptable
+ When you @mention snookbot and ask "Who is interruptable today?"
+ Then @snookbot will send you a list of who is interruptable and when.

Example response:
```"Looks like:"

**Lili** is **This Morning**
**Mat** is **This Afternoon**
**Izzy** is **All Day**
```

**Scenario: Finding out who is interruptable right now**

+ Given you want to find out who is interruptable right now for a call
+ When you @mention snookbot and ask "Who is interruptable now?"
+ Then @snookbot will send you a list of people who are active
+ And whose interruptable status matches the current time of day.

```Example reponse: **Mat** and **Victoria** are interruptable right now.```


## Weather report

**Scenario: Getting a Snook weather report**

+ Given you want to get a weather report for the mood in Snook
+ When you ask @snookbot "What's the weather like today?"
+ Then @snookbot will see how people are feeling and prepare a weather report.

Example weather reports:
```
"It's going to be a sunny, sunny day",
"Looks like a warm day"
"Cloudy with a chance of rain",
"Generally sunny but there might be a few stormy clouds"
```
+ I have questions here, maybe this isn't appropriate...we don't want to stigmatise people who.
+ What do we need to think about legally and from a HR perspective of people making their mental health visible like this?
+ People can chose not to...?

Alternatively:
```
*Lili* is having a 🌞 day
*Mat* is have a 🌧 day
*Emma* is having a 🌞

OR

*Lili* and *Emma* are having a 🌞 day
*Mat* is having a 🌧 day
```

**Scenario: Getting a weather report by studio**

+ Given you want to get a weather report for the mood in a Snook studio
+ When you ask @snookbot "What's the weather like in {location}?"
+ Then @snookbot will see how people are feeling and prepare a weather report.

Example weather reports:

```
min = sunny, mode = sunny, max = sunny - 
min = cloudy, mode = sunny, max = sunny - 
min = rainy, mode = sunny, max = sunny - 
min = stormy, mode = sunny, max = sunny - 

min = cloudy, mode = cloudy, max = sunny - 
min = cloudy, mode = cloudy, max = cloudy -
min = rainy, mode = cloudy, max = sunny - 
min = stormy, mode = cloudy, max = sunny - 

"It's going to be a sunny, sunny day in {location}", 
"Cloudy with a chance of rain in {location}", 
"It might be a little stormy later in {location}"
```


## Next free

**Scenario: Find out when one or more co-workers are next free for a check in**

+ Given that you want to organise a meeting with people
+ When you ask @snookbot to "When are @name, @name, and @me next free?"
+ Then @snookbot will ask you for more details
    + In what time frame?
        + This week
        + The next two weeks
        + This month
    + For how long?
        + 20 minutes
        + 50 minutes
+ Then @snookbot will look through everyone's calendars to find the first slot in our calendars when everyone is free.
+ And ask whether you want to put it people's diaries.