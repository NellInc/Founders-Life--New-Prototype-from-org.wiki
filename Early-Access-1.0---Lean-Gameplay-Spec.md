# Early Access 1.0 Lean Gameplay Spec

## Objective
Survive for 4 weeks of your founder life (note: 52 weeks in full version)

## Play
React to events by liking or disliking to choose your own founder adventure.

Your reaction to each event has a direct impact - sometimes positive, sometimes negative - on your Founder KPIs:
- Productivity (Your Startup Wellbeing)
- Savings (Your Financial Wellbeing)
- Energy (Your Physical Wellbeing)
- Mindfulness (Your Mental Wellbeing).

The following Founder KPIs are displayed as 'power bars' and are capped at 100%:
- Productivity
- Savings
- Energy

The following Founder KPIs are displayed as figures and are uncapped:
- Savings

Fail Conditions:
- When any of your Founder KPIs drop to 0, then it's game over.

## Rules

### Scope
- The MVP game is a single episode (the final game contains 12).
- Each episode consists of four weeks of play.

### Play
- Each week consists of 7 days.
- Each day consists of 1 event.
- Each event poses a question to the player.
- Each event has 2 answer options: Like or Dislike.
- Each answer directly affects on of the 4 Founder KPI resources in the game: 
    - Productivity
    - Savings
    - Energy
    - Mindfulness.
- The player begins the episode with the following Founder KPI rating: 
    - Productivity: 75%
    - Savings: $5,000 
    - Energy: 75% 
    - Mindfulness 75%.
- The game is over when any Founder KPI rating drops to 0.

### Game Over
The game is over when _any_ of the Founder KPI ratings drop to 0.

When the game is over, Nell returns to screen to inform the player of what's happened.

KPI Status | KPIs | Dialogue
------------ | ------------- | -------------
<1% | #Productivity | Game over, #NAME. Your Startup Productivity has dropped below zero. You survived #DAYS as a founder.”
<1% | #Savings | Game over, #NAME. You have run out of savings. You survived #DAYS as a founder.”
<1% | #Energy | Game over, #NAME. Your Energy level has dropped below zero. You survived #DAYS as a founder.”
<1% | #Mindfulness | Game over, #NAME. Your Mindfulness level has dropped below zero. You survived #DAYS as a founder.”

![game over ceremony](https://user-images.githubusercontent.com/7693171/31584633-4419ea5e-b1c3-11e7-8aee-009ecaa349d7.png)

### Events
- Each event belongs to a specific Founder KPI category 'bucket' (e.g. Productivity), the event narrative is themed accordingly. 

![screen shot 2017-10-16 at 11 48 21](https://user-images.githubusercontent.com/7693171/31600598-1e1d4116-b268-11e7-8e16-b14d296de43b.png)

- In the MVP the player encounters are 28 events (7 per week).

- Each event is randomly selected from any of the four Founder KPI category buckets.
- In total, there are 10 events per category bucket (40 in total).
- 5 of which are Major Events (large positive/negative consequence)
- 5 of which are Minor Events (small positive/negative consequence)

![screen shot 2017-10-16 at 11 48 51](https://user-images.githubusercontent.com/7693171/31600611-2f3c34b6-b268-11e7-9589-e9ea48a9db32.png)

- Each week contains at least one event from each of the four buckets.
- Two consecutive events cannot be drawn from the same category bucket.
- When an event has been used in play, it is discarded (i.e. no events are repeated in a single game).

NOTE: Please refer to the [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1ZQGEFWjuSCgXefhonneAWAiNZtioi-B_C_qm_P_x35w/edit?usp=sharing) for the latest draft of events content.

### Portioning
-  A week is complete when the player completes one full week of play without having any of their Founder KPI ratings drop to 0.
- An episode is complete when the player completes four full weeks of play without having any of their Founder KPI ratings drop to 0.

### Rewards
Each week of play is marked with a Founder Performance Review.
Players are rewarded for how well they performed in each of their Founder KPIs.

Their performance is reviewed as follows:

Rating | Formula
------------ | -------------
Productivity Rating | % Remaining converted into a rounded number
Energy | % Remaining converted into a rounded number
Mindfulness | % Remaining converted into a rounded number
Savings | $ Remaining converted into a rounded number
Days as Founder | Rolling days as founder tally
Founder Level | Current XP Rating 
**Founder Points Earned** | Productivity + Energy + Mindfulness + Savings + Days as Founder * Founder Level

Their performance is converted into Founder Points. Founder Points are the 'currency' used to manage the player's XP rating.

The XP levels are chunked as follows:

XP Level | Founder Status | Founder Points (FP) Bracket
------------ | ------------- | -------------
Founder Level 1 | "Starting Up" | 1 - 9,999 FP
Founder Level 2 | "Tiny Traction" | 10,000 - 99,999 FP
Founder Level 3 | "Incubating" | 100,000 - 249,999 FP
Founder Level 4 | "Problem/Solution Fit" | 250,000 - 499,999 FP
Founder Level 5 | "Raising Seed" | 500,000 - 999,999 FP
Founder Level 6 | "Accelerating" | 1,000,000 - 1,999,999 FP
Founder Level 7 | "Product/Market Fit" | 2,000,000 - 4,999,999 FP
Founder Level 8 | "Raising Series A" | 5,000,000 - 9,999,999 FP
Founder Level 9 | "Preparing for IPO" | 5,000,000 - 9,999,999 FP
Founder Level 10 | "Unleashing a Unicorn" | 10,000,000 +

When a player breaks through the max, they level up to the next level. Levelling up an XP unlocks the following:
- A scoring multiplier (ie. XP 2 gives the player an x2 multiplier)
- A Founderpedia Achievement.

### Achievements
Achievements come in the form of Founderpedia entries, unlocked each time a player levels up their XP.

**Founderpedia Achievements**

Founder Level | Achievement Title | Achievement Icon Colour
------------ | ------------- | -------------
Founder Level 1 | "Founder vs. Entrepreneur" | Yellow
Founder Level 2 | "Creators, Farmers & Nestors" | Orange
Founder Level 3 | "The Founder Virtue" | Maroon
Founder Level 4 | "The Founder's Tightrope" | Lime
Founder Level 5 | "Placeholder" | Aqua
Founder Level 6 | "Placeholder" | Blue
Founder Level 7 | "Placeholder" | Navy
Founder Level 8 | "Placeholder" | Silver
Founder Level 9 | "Placeholder" | Fuchsia
Founder Level 10 | "Placeholder" | Olive

Notes:
- Hex values for colours should be referenced from [here](http://clrs.cc)
- Trophy icon asset pack (with transparent background) can be downloaded from:  
[Achievement-Icons.zip](https://github.com/NellWatson/Founders-Life--New-Prototype/files/1385377/Achievement-Icons.zip)
- Lock icon asset pack (with transparent background) can be downloaded from:  
[lock.zip](https://github.com/NellWatson/Founders-Life--New-Prototype/files/1539261/lock.zip)

**Founderpedia Dialogue**

Founder Level | Achievement Title | Achievement Dialogue
------------ | ------------- | -------------
Founder Level 1 | "Founder vs. Entrepreneur" | [01-Founderpedia-Entry.txt](https://github.com/NellWatson/Founders-Life--New-Prototype/files/1539267/01-Founderpedia-Entry.txt)
Founder Level 2 | "Creators, Farmers & Nestors" | tbc
Founder Level 3 | "The Founder Virtue" | tbc
Founder Level 4 | "The Founder's Tightrope" | tbc
Founder Level 5 | "Placeholder" | tbc
Founder Level 6 | "Placeholder" | tbc
Founder Level 7 | "Placeholder" | tbc
Founder Level 8 | "Placeholder" | tbc
Founder Level 9 | "Placeholder" | tbc
Founder Level 10 | "Placeholder" | tbc

**Founderpedia In-Game Flow**

1. Player levels up XP. 
![founderpedia 1](https://user-images.githubusercontent.com/7693171/33718238-263b799e-db76-11e7-9083-1743fee09594.png)

2. Alert drops down from top of scene (see classic Xbox 'achievement unlocked' ceremony) and stays on screen for the remainder of the ceremony.
![founderpedia 2](https://user-images.githubusercontent.com/7693171/33718260-3af75786-db76-11e7-84d0-4df5de2097f6.png)

3a. Once the ceremony is over, Achievement icon appears on HUD.
![founderpedia 3a](https://user-images.githubusercontent.com/7693171/33718291-52d949ea-db76-11e7-90ff-f4c7535facf3.png)

3b. Achievement icon pulses to attract attention (as per 'classic' Founder Life HUD). 
![founderpedia 3b](https://user-images.githubusercontent.com/7693171/33718301-59f7d1f6-db76-11e7-8c63-c2030a779931.png)

4. Selecting Achievement icon takes the player to Founderpedia 'trophy cabinet'. (All locked trophies are greyed out, as per map scene). Note: Exit is active, takes the player back to the previous scene.
![founderpedia 04](https://user-images.githubusercontent.com/7693171/33718315-63ed614e-db76-11e7-9744-1895a106f6d5.png)

5. Selecting Achievement 01 takes player opens Founderpedia dialogue box. Note: Exit is active, takes the player back to the previous scene.
![founderpedia 05](https://user-images.githubusercontent.com/7693171/33718329-6ae529d2-db76-11e7-8fbd-7b2d0e932ecd.png)

### Feedback
Based on their weekly performance, player's receive contextual advice -  - from Nell prior to the beginning of the next week 

(eg. if they ended the week with a poor Energy rating, Nell will tell them, “Being a founder is physically tough, you need to proactively manage your energy.”.)

Performance Feedback:

KPI Status | KPIs | Dialogue
------------ | ------------- | -------------
If <30% | #Productivity | Being a founder demands vision *and* momentum, you need to start being ruthless with your focus.”
If <30% | #Energy | “Being a founder is physically tough, you need to proactively manage your energy.”
If <30% | #Mindfulness | “Being a founder is mentally exhausting, you need to be mindful of your mental well-being.”
If <30% | #Savings | “Being a founder is financially draining, you need to strike a balance between investing in your dreams and being frugal with your cash reserves.”
If <30% | #Energy and #Productivity | “Being a founder demands vision *and* momentum, you need to start being ruthless with your focus. But you also need to pro-actively manage your energy.”
If <30% | #Energy and #Mindfulness | "Being a founder is physically tough and mentally exhausting, you need to proactively manage your energy and be mindful of your mental well-being.”
If <30% | #Energy and #Savings| “Being a founder is physically tough and financially draining, you need to proactively manage your energy and strike a balance between investing in your dreams and being frugal with your cash reserves.”
If <30% | #Mindfulness and #Productivity | “Being a founder demands vision *and* momentum, you need to start being ruthless with your focus. But you also need to pro-actively manage your mental wellbeing.”
If <30% | #Mindfulness and #Savings | “Being a founder is mentally exhausting and financially draining, you need to be mindful of your mental well-being and strike a balance between investing in your dreams and being frugal with your cash reserves.”
If <30% | #Savings and #Productivity | “Being a founder demands vision *and* momentum, you need to start being ruthless with your focus. But even the most radical focus is worthless without enough cash reserves to fund yourself.”
If <30% | #Energy, #Mindfulness and #Savings | "Wow, things are almost spinning out of control. You need to take a step back and start focusing on what's really important in your startup and your life. Try and eliminate all other distractions."
If <30% | #Energy, #Mindfulness and #Productivity | "Wow, things are almost spinning out of control. You need to take a step back and start focusing on what's really important in your startup and your life. Try and eliminate all other distractions."
If <30% | #Savings, #Mindfulness and #Productivity | "Wow, things are almost spinning out of control. You need to take a step back and start focusing on what's really important in your startup and your life. Try and eliminate all other distractions."
If <30% | #Savings, #Mindfulness, #Energy and #Productivity | "Wow, things are almost spinning out of control. You need to take a step back and start focusing on what's really important in your startup and your life. Try and eliminate all other distractions."
Else | (e.g. Founder KPIs are all >30%) | "Congratulations, things are going great. But don't get complacent, founder life is a constant tension between taking care of your business and taking care of yourself."

## Information Design
The game employs a uniform User Interface throughout play to maximise player convenience and minimise development labour.

**Standard User Interface of Play**
![early-access-ui](https://user-images.githubusercontent.com/7693171/31583354-2dffbac2-b1ab-11e7-9d1e-2e8367e2c799.png)

**Annotated User Interface of Play**
![early-access-ui-annotated](https://user-images.githubusercontent.com/7693171/31583358-4067597c-b1ab-11e7-93d3-1fb4bedb06f4.png)

Key:

UI Note # | Name | Purpose | Icon
------------ | ------------- | ------------- | -------------
1 | Days as Founder indicator | Shows a rolling counter of 'days survived as founder', increments by one at the successful conclusion of an event | n/a
2 | Productivity indicator | Shows the current level of Productivity (startup wellbeing) | ![rocket-50](https://user-images.githubusercontent.com/7693171/31583369-78493d74-b1ab-11e7-8a85-9e5d78c2fd23.png)
3 | Energy indicator | Shows the current level of Energy (physical wellbeing)  | ![charge_battery-50](https://user-images.githubusercontent.com/7693171/31583371-83197732-b1ab-11e7-8acf-de1be8e1016f.png)
4 | Mindfulness indicator | Shows the current level of Mindfulness (mental wellbeing) Productivity  | ![meditation_guru-50](https://user-images.githubusercontent.com/7693171/31583373-8cf47162-b1ab-11e7-8c75-c0d350cc5c3c.png)
5 | Savings indicator | Shows the current level of savings | n/a
6 | Like / Dislike selectors avatar | Allows the player to respond to events by selecting either: Like or Dislike  | Icon
7 | Character avatar | Avatar of character delivering the current event to the player | n/a
8 | Dialogue box | Dialogue associated with current event | n/a

Asset Notes:
Icon packs for Productivity, Energy, Mindfulness and Like/Dislike are downloaded from the link below:
[FL-Icons.zip](https://github.com/NellWatson/Founders-Life--New-Prototype/files/1385313/FL-Icons.zip)

## Key Scenes

01. Mode Select
[tbc, low priority]

02. Startup Ceremony
[tbc, low priority
- needs to remix current dialogue to incorporate first encounters
- reduce the Startup emphasis, needless exposition?]

03. Play Preview
[tbc, low priority
- a 'hero's journey', a map that _feels_ like a journey worth taking
- what information needs to be incorporated to a) set the context, b) reinforce goals and c) motivate players?]

04. Play

a) Encounter Event
![play 01 event](https://user-images.githubusercontent.com/7693171/31584529-2f915a38-b1c1-11e7-9136-9aedd989e773.png)

b) Take Action
![play 02 action](https://user-images.githubusercontent.com/7693171/31584540-59dd259c-b1c1-11e7-9379-502087ee710f.png)

c) Observe Consequences
![play 03 consequence](https://user-images.githubusercontent.com/7693171/31584542-651407a0-b1c1-11e7-8e71-42666b3a61c6.png)

d) End of Week Ceremony
![play 04 end of week](https://user-images.githubusercontent.com/7693171/31584548-74dfcaa2-b1c1-11e7-84b0-c386bef39ff0.png)

5. Play: Game Over
![game over ceremony](https://user-images.githubusercontent.com/7693171/31584656-9be44248-b1c3-11e7-9368-5a1355c94459.png)

06. Play Review. 
a) Performance Review
![game review a](https://user-images.githubusercontent.com/7693171/31584884-64399ab4-b1c8-11e7-80cd-cd626cb127ab.png)

b) XP Review Feedback
![game review b](https://user-images.githubusercontent.com/7693171/31584889-700077b4-b1c8-11e7-90b2-5c82ded35c28.png)

c) Performance Feedback
![performance review ceremony](https://user-images.githubusercontent.com/7693171/31584892-7e41ae2e-b1c8-11e7-9d83-899983fd18fc.png)

08. FounderPedia Repo
[tbc, low priority]

## To be specified
- Character design (we need a small cast of characters to deliver the events)
- Ceremony design (we need to itemise all ceremonies - major and minor - and their components)
- Components list (we need to itemise all components - audio, visual and content)
- Variables (we need to identify what variables we can 'pull out' to balance the best game)

## Things currently deferred
- Event consequences affecting multiple KPIs (eg. Energy and Savings)
- Event branching (eg. Event: Y can only occur if player LIKED Event: X)

