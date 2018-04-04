## Table of Contents
* [Objective](#objective)
* [Scope](#scope)
* [Play](#play)
* [Rules](#rules)
* [Rewards](#rewards)
* [Structure](#structure)
* [Key Scenes](#key-scenes)
* [Components](#components)
* [Versions](#versions)
* [Further Reading](#further-reading)

## Objective

### *What is Alpha?*
This is the first pass of the full product - the MVP extended to incorporate the full product scope, style, substance and structure. 

### *Who is Alpha for?*
Alpha is for early adopters only:

* Aspirant and early stage entrepreneurs who play games.

### *What are we trying to prove or learn?*
With Alpha, we are confronting three critical assumptions:

* The MVP game loop is scalable and engaging (once 'real' narrative content is added).
* The MVP meta-progression is scalable and engaging  (once 'real' narrative content is added).
* The 'Recode' narrative content can be recycled/remixed into events, achievements and episodic storyline arcs.

In addition, we are proving the suitability (and additive properties) of the proposed audio-visual style (cf. [Beddy Butler](https://www.nellwatson.com/projects/)).

### *What is the fidelity of this release?*
This version incorporates the first production pass of:

* audio
* video
* narrative content
* episodic portioning
* meta-progress (eg. achievements)
* meta-performance analysis
* global leaderboards.

This version gives the first real impression of how the product looks, sounds, feels and flows at (target) scale.

### *What is the definition of done?*

Alpha 1.0 is done - shippable - when we meet the following expectations:

* Gameplay. A single session of play is playful, convenient and dramatic.
* Narrative. The narrative design entertains, engages and educates.
* Progression. The player's Progression feels dramatic and worthwhile.
* Performance. The player feels like the star of the show - their performance is recognised, celebrated and shared.
* Production. The established repertoire is contextual, editable, extendable and manageable.

### *What does winning look like?*
We are ready to exit Alpha and proceed to the Beta phase when we realise the following hypothesis:

* We believe that...a production pass of narrative design
* Will result in...a Founder Life experience that entertains, engages and educates.
* We will have confidence to proceed when...7/10 players complete the First Episode, 5/10 players launch the second episode, and 1/10 players complete all ten episodes.

[Back](#table-of-contents)

## Scope

### *How much play is there??*
* There are 12 chapters, unlocked in chronological order.
   * The experience is linear. The only way you can play a chapter is by completing the previous chapter (otherwise it is locked out).
* Each chapter has its own (light) narrative theme - eg. 'Meet Your Mentor' - but each chapter is part of a coherent 'founder life' story arc.
* Each chapter consists of 4 weeks.
* Each week consists of 7 events.
* In total, there are 336 events (7 events per week x 4 weeks per chapter x 12 chapters)

Notes: 
* All events are specific to their chapter 
* Though contextually enhanced/remixed events can be recycled for use in later chapters
* Events are randomised in their delivery (eg. a chapter 1 event can occur as Chapter01-Week01-Event-01 or Chapter01-Week03-Event04)
* The only exception is the final event in each chapter - this is the stage-managed 'finale' event that concludes the chapter's storyline and pushes the narrative arc forward (eg. player finds a mentor).

[Back](#table-of-contents)

## Play
### *Can you describe core play?*
React to events by liking or disliking to choose your own founder adventure.

Your reaction to each event has a direct impact - sometimes positive, sometimes negative - on your Founder KPIs:

* Productivity (Your Startup Wellbeing)
* Savings (Your Financial Wellbeing)
* Energy (Your Physical Wellbeing)
* Mindfulness (Your Mental Wellbeing).

The following Founder KPIs are displayed as 'power bars' and are capped at 100%:
* Productivity
* Savings
* Energy

The following Founder KPIs are displayed as figures and are uncapped:
* Savings

Fail Conditions:
* When any of your Founder KPIs drop to 0, then it's game over.

[Back](#table-of-contents)

## Rules

### *What rules are followed*

#### Play
- Each week consists of 7 days.
- Each day consists of 1 event.
   - Each event poses a question to the player.
   - Each event has 2 answer options: Like or Dislike.
   - Each answer directly affects one of the 4 Founder KPI resources in the game:
      - Productivity
      - Savings
      - Energy
      - Mindfulness.
   - eg. Like = +10 Productivity, +10 Energy, -10 Mindfulness, -$0

- The player begins the episode with the following Founder KPI rating:
   - Productivity: 75%
   - Savings: $5,000
   - Energy: 75%
   - Mindfulness 75%.

#### Game Over Fail Conditions
- The game is over when any Founder KPI rating drops to 0.

When the game is over, Nell returns to screen to inform the player of what's happened.

KPI Status | KPIs | Dialogue
------------ | ------------- | -------------
<1% | #Productivity | Game over, #NAME. Your Startup Productivity has dropped below zero. You survived #DAYS as a founder.”
<1% | #Savings | Game over, #NAME. You have run out of savings. You survived #DAYS as a founder.”
<1% | #Energy | Game over, #NAME. Your Energy level has dropped below zero. You survived #DAYS as a founder.”
<1% | #Mindfulness | Game over, #NAME. Your Mindfulness level has dropped below zero. You survived #DAYS as a founder.”

![game over ceremony](https://user-images.githubusercontent.com/7693171/36968344-bafb3e3a-207b-11e8-8688-0eac5f24bb8f.png)

### Events
- Each event belongs to a specific Founder KPI category 'bucket' (e.g. Productivity, Mindfulness, etc), the event's narrative is themed accordingly. 

![screen shot 2017-10-16 at 11 48 21](https://user-images.githubusercontent.com/7693171/31600598-1e1d4116-b268-11e7-8e16-b14d296de43b.png)

- In Alpha the player, there are 336 events (7 events per week x 4 weeks per chapter x 12 chapters).

- Each event is randomly selected from any of the four Founder KPI category buckets.
- There are 7 events per category per chapter (28 per chapter in total).
- Events are notionally Major or Minor Events. This determines the scale of consequences.
- Each week contains at least one event from each of the four buckets.
- Two consecutive events cannot be drawn from the same category bucket.
- When an event has been used in play, it is discarded (i.e. no events are repeated in a single game).
- Each Chapter ends with a Finale event, providing a contextual culmination to the chapter (ie. Find a Mentor).

NOTE: Please refer to the [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1ZQGEFWjuSCgXefhonneAWAiNZtioi-B_C_qm_P_x35w/edit?usp=sharing) for the MVP events content.

### Portioning
-  A week is complete when the player completes one full week of play without having any of their Founder KPI ratings drop to 0.
- An episode is complete when the player completes four full weeks of play without having any of their Founder KPI ratings drop to 0.

## Rewards
### *How are players rewarded for their efforts?*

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

### Feedback

#### Performance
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

#### Rewards
Achievements come in the form of Founderpedia entries, unlocked each time a player levels up their XP.

**Founderpedia Achievements**

Founder Level | Achievement Title | Achievement Icon Colour
------------ | ------------- | -------------
Founder Level 1 | "Founder vs. Entrepreneur" | Yellow
Founder Level 2 | "Creators, Farmers & Nestors" | Orange
Founder Level 3 | "The Founder Virtue" | Maroon
Founder Level 4 | "The Founder's Tightrope" | Lime
Founder Level 5 | "_tbd_" | Aqua
Founder Level 6 | "_tbd_" | Blue
Founder Level 7 | "_tbd_" | Navy
Founder Level 8 | "_tbd_" | Silver
Founder Level 9 | "_tbd_" | Fuchsia
Founder Level 10 | "_tbd_" | Olive

[Back](#table-of-contents)

## Structure
### *How is the product structured?*
![product structure](https://user-images.githubusercontent.com/7693171/36944382-66193380-1fb4-11e8-9b2c-5ee4f599bcfe.png)

[Back](#table-of-contents)

## Key Scenes
### *What are the key scenes?*
**1. Cover**

a. Cover ![01a cover](https://user-images.githubusercontent.com/7693171/37028581-1f90cc20-214e-11e8-9324-99f41bea2db4.png)
b. Help ![Help](https://user-images.githubusercontent.com/7693171/37014950-7734be90-211d-11e8-9b22-1034ff50db17.png)

**2. Tutorial**

a. Tutorial ![Help](https://user-images.githubusercontent.com/7693171/37014901-238554f8-211d-11e8-979a-e6ebfe39f15e.png)

b. Roadmap ![Roadmap](https://user-images.githubusercontent.com/7693171/37014904-270df90e-211d-11e8-8991-b5cbc05e2f58.png)

**3. Play**

a. Play ![Play](https://user-images.githubusercontent.com/7693171/37014925-4e7fdfb6-211d-11e8-96d2-36a111eba003.png)

b. End of Week ceremony ![End of Week ceremony](https://user-images.githubusercontent.com/7693171/37014926-4eb531ca-211d-11e8-9a32-93f1d771414b.png)

**4. Performance Review**

a. Performance Review ![04a performance review a](https://user-images.githubusercontent.com/7693171/37014927-4ee81b8a-211d-11e8-9951-6dbd66113d85.png)

b. Performance Review ![04b performance review b](https://user-images.githubusercontent.com/7693171/37014928-4f1bb198-211d-11e8-8fc5-143cf8fd23e9.png)

c. Performance Review ![04c performance review c](https://user-images.githubusercontent.com/7693171/37014929-4f4f25a0-211d-11e8-9a4e-9245e286fadb.png)

**5. Game Over**

a. Game Over ![05a game over](https://user-images.githubusercontent.com/7693171/37014930-4f858c80-211d-11e8-81f8-fd0b59c0f50e.png)

**6. Achievement Unlocked**

a. Achievement Unlocked ![06a achievement unlocked a](https://user-images.githubusercontent.com/7693171/37014931-4fbfe704-211d-11e8-80af-8414e1b0d5ee.png)

b. Achievement Unlocked ![06b achievement unlocked b](https://user-images.githubusercontent.com/7693171/37014933-4ff9b0b0-211d-11e8-81a4-15093e4ee2ae.png)

c. Achievement Unlocked ![06c achievement unlocked c](https://user-images.githubusercontent.com/7693171/37014934-5052eba8-211d-11e8-95b9-81a687bf8b50.png)

## Components

![founder life components list](https://user-images.githubusercontent.com/7693171/37250942-9e1cdff4-2520-11e8-9904-c0eefa25fd96.png)

Note: A3 PDF version can be downloaded from [here](https://github.com/NellWatson/Founders-Life--New-Prototype/files/1800126/Founder.Life.Components.List.pdf).

### *What are the critical components?*

**The Stage**
- The playscape, the environment in which play takes place.
- This is a fixed camera diorama
- The stage contains three layers: 
   - Background, this is the location
   - Middleground, this is the space characters occupy 
   - Foreground, a 'supernatural' layer upon which key information is displayed
![03c the stage components](https://user-images.githubusercontent.com/7693171/37017316-ae3b26c0-2129-11e8-91ae-1e8f757b6a19.png)
- Locations. Each chapter has a unique location (background), that highlights the player's journey (eg. from bedroom to unicorn).

**The User Interface**
- The game employs a uniform User Interface throughout play to maximise player convenience and minimise development effort.
![user interface annotation](https://user-images.githubusercontent.com/7693171/37018104-97032090-212c-11e8-9451-6445a44d1bcf.png)

Key:

UI Note # | Name | Purpose | Icon
------------ | ------------- | ------------- | -------------
1 | Days as Founder indicator | Shows a rolling counter of 'days survived as founder', increments by one at the successful conclusion of an event | n/a
2 | Productivity indicator | Shows the current level of Productivity (startup wellbeing) | ![rocket-50](https://user-images.githubusercontent.com/7693171/31583369-78493d74-b1ab-11e7-8a85-9e5d78c2fd23.png)
3 | Energy indicator | Shows the current level of Energy (physical wellbeing)  | ![charge_battery-50](https://user-images.githubusercontent.com/7693171/31583371-83197732-b1ab-11e7-8acf-de1be8e1016f.png)
4 | Mindfulness indicator | Shows the current level of Mindfulness (mental wellbeing) Productivity  | ![meditation_guru-50](https://user-images.githubusercontent.com/7693171/31583373-8cf47162-b1ab-11e7-8c75-c0d350cc5c3c.png)
5 | Savings indicator | Shows the current level of savings | n/a
6 | Like / Dislike selectors avatar | Allows the player to respond to events by selecting either: Like or Dislike  | Icon
7 | Character Action Figure | Action figure of character delivering the current event | n/a
8 | Character Name | Name of character delivering current event | n/a
9 | Character Avatar | Avatar of character delivering current event | n/a
10 | Dialogue box | Dialogue associated with current event | n/a

**The Cast**
- The characters the player interacts with on the founder journey.
- Characters have no material influence on play, they simply deliver events.
- In total, there are 10 characters.

**The Narrative**
- Narrative. The narrative design entertains, engages and educates.
- Each chapter has its own thematic narrative - eg. 'Meet Your Mentor' - but each chapter is part of a coherent 'founder life' story arc.
- Each chapter consists of 4 weeks.
- Each week consists of 7 events.
- In total, there are 336 events (7 events per week x 4 weeks per chapter x 12 chapters)

## Versions
### *What is the iteration path for Alpha?*

1. Inception
   1. ~~Sean confirms roadmap~~
   1. ~~Sean prepares itch.io publishing~~
   2. ~~Dipesh establishes itch.io publishing pipeline~~
   2. ~~Sean publishes Alpha User Experience Map~~
   3. ~~Sean publishes Alpha Gameplay Spec~~
   4. Sean publishes Alpha 0.1 Revision Tasks
   5. Sean publishes Alpha Art Brief
   6. Sean publishes Alpha Narrative Brief
   7. Sean confirms Founder Life is live on itch.io
   8. Sean confirms Alpha backlog
8. Production
   1. Alpha production begins - code, art, narrative, etc
      1. Narrative: an 'Alpha First Draft' of Chapter 1 is established and tested. Using this as a baseline, design considerations are refined and production constraints are adjusted (eg. amount of chapters, events per chapter, etc).
      1. Art: Alpha key scenes are visualised. Using this as a baseline, design considerations are refined and production considerations are adjusted (eg. amount of backgrounds, character overheads, achievement design process, etc).
   1. Building on the baseline learning, asset production begins.
   1. Art, narrative and audio assets are combined to create internally testable, iterative Alpha versions.
   1. Alpha 1.0 candidate is refined.
   1. Alpha 1.0 is published via itch.io
8. Iterations
   1. Alpha 1.x iterations are published, refining the baseline experience.
   1. Alpha meets the definition of done.
   1. Alpha validates its hypothesis.

[Back](#table-of-contents)

## Further Reading
- [Narrative Brief](https://github.com/NellWatson/Founders-Life--New-Prototype/wiki/Alpha-1.0-Narrative-Design-Brief)
- [Visual Brief](#tbc)
- [Audio Brief](#tbc)

[Back](#table-of-contents)