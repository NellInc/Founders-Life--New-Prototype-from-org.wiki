# Early Access 1.0 Lean Gameplay Spec

![](https://brkeogh.files.wordpress.com/2017/07/whoelsemakesvideogames-001.jpeg?w=584)

## Objective
Survive for 4 weeks of your founder life (note: 52 weeks in full version)

## Play
React to events by liking or disliking to choose your own founder adventure.

Your reaction to each event has a direct impact - sometimes positive, sometimes negative - on your Founder KPIs:
- Productivity (Your Startup)
- Savings (Your Bootstrapping Runway)
- Energy (Your Physical Health)
- Mindfulness (Your Mental Health).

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
    - Productivity: 100%
    - Savings: $5,000 
    - Energy: 100% 
    - Mindfulness 100%.
- The game is over when any Founder KPI rating drops to 0.

### Events
- Each event belongs to a specific Founder KPI 'bucket' (e.g. Productivity), the event narrative is themed accordingly. 

![Founder Life Event Buckets 01](https://drive.google.com/file/d/0B8XOghYGT2qOX1dyVzQ2bDAwZmc/view?usp=sharing)

- In the MVP the player encounters are 28 events (7 per week).

- Each event is randomly selected from any of the four Founder KPI buckets.
- In total, there are 24 events per bucket.
- 12 of which are Major Events (large postive/negative consequence)
- 12 of which are Minor Events (small positive/negative consequence)

![Founder Life Event Buckets 02](https://drive.google.com/file/d/0B8XOghYGT2qOQzBVN0NNMTZ5d0U/view?usp=sharing)

- Each week contains at least one event from each of the four buckets.
- Two consecutive events cannot be drawn from the same bucket.
- When an event has been used in play, it is discarded (i.e. no events are repeated in a single game).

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
**Founder Points** | Productivity + Energy + Mindfulness + Savings + Days as Founder * Founder Level

Their performance is converted into Founder Points. Founder Points are the 'currency' used to manage the player's XP rating.

The XP levels are chunked as follows:

XP Level | Founder Status | Founder Points (FP) Bracket
------------ | ------------- | -------------
Founder Level 1 | "Starting Up" | 1 - 49,999 FP
Founder Level 2 | "Tiny Traction" | 50,000 - 149,999 FP
Founder Level 3 | "Incubating" | 150,000 - 249,999 FP
Founder Level 4 | "Problem/Solution Fit" | 250,000 - 499,999 FP
Founder Level 5 | "Raising Seed" | 500,000 - 999,999 FP
Founder Level 6 | "Accelerating" | 1,000,000 - 1,999,999 FP
Founder Level 7 | "Product/Market Fit" | 2,000,000 - 4,999,999 FP
Founder Level 8 | "Raising Series A" | 5,000,000 - 9,999,999 FP
Founder Level 9 | "Preparing for IPO" | 5,000,000 - 9,999,999 FP
Founder Level 10 | "Unleashing a Unicorn" | 10,000,000 +

Levelling up an XP unlocks the following:
- A scoring multiplier (ie. XP 2 gives the player an x2 multiplier)
- A Founderpedia Achievement:

Founder Level | Achievement Dialogue | Achievement Icon
------------ | ------------- | -------------
Founder Level 1 | "Founder Level 1 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 2 | "Founder Level 2 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 3 | "Founder Level 3 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 4 | "Founder Level 4 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 5 | "Founder Level 5 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 6 | "Founder Level 6 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 7 | "Founder Level 7 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 8 | "Founder Level 8 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 9 | "Founder Level 9 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC
Founder Level 10 | "Founder Level 10 Founderpedia Bite-Sized Wisdom [Placeholder]" | TBC

### Feedback
Based on their weekly performance, player's receive contextual advice -  - from Nell prior to the beginning of the next week 

(eg. if they ended the week with a poor Energy rating, Nell will tell them, “Being a founder is physically tough, you need to proactively manage your energy.”.)

Performance Feedback:

KPI Status | KPIs | Dialogue
------------ | ------------- | -------------
If <30% | #Productivity | Being a founder demands vision *and* momentum, you need to start being ruthless with your focus.”
If <30% | #Energy | “Being a founder is physically tough, you need to proactively manage your energy.”
If <30% | #Mindfulness | “Being a founder is mentally exhausting, you need to be mindful of your mental well-being.”
If <30% | #Mindfulness | “Being a founder is financially draining, you need to strike a balance between investing in your dreams and being frugal with your cash reserves.”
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