## Overview

PC&sup2; manages contest time by maintaining a notion called the _contest clock_.  The contest clock is disassociated from real time; rather, it keeps track of how much "contest time" has elapsed relative to the configured "contest length".

Initially, the contest clock is _stopped_ (that is, configuring a new contest initializes the contest clock to the "stopped" state).  No time elapses on the contest clock when it is stopped, regardless of how much real time passes.
Shutting down a contest (meaning, shutting down the PC&sup2; server) _while the contest clock is stopped_ and then restarting the server at a later time (even days or months later) causes no time to elapse on the contest clock.

The contest is considered to be "not running" when the contest clock is stopped, and certain actions (such as a Team sending a [[Submission]] to the judges) are blocked when the contest is not running. A contest (meaning, the contest clock) can be _started_ in one of two ways: _manually_ or _automatically_ (see below).  

When the contest clock is started it takes on the value of _the amount of time remaining in the contest_.  The first time the contest clock is started, this value will be the configured _contest length_; thereafter -- for example if the contest clock is subsequently stopped and then restarted -- the value taken on by the clock when it is restarted will be the amount of _time remaining_ in the contest, which is to say the difference between the originally-specified contest length and the amount of time which elapsed while the clock was previously running.

At all times when the contest is running, the contest clock continually "counts down" from its current value toward zero.  (What happens when it reaches zero depends on the value of the **Stop contest automatically** checkbox on the [[Administrator client]]; see the PC&sup2; Contest Administrator's Guide for details).

The current value of the contest clock is used to "timestamp" submissions. Contest clock timestamps in submissions are always in whole minutes and are used as the "submission time" value which is used in scoring calculations (for example in the [[Scoreboard Client]]). (The system also maintains an internal timestamp at the millisecond precision level, but scoreboard calculations follow the ICPC standard scoring scheme of minute-resolution.)

In a [Multi-Site contest](https://github.com/pc2ccs/pc2v9/wiki/Multi-site-Support) each site has its own contest clock; the clocks at different sites can be started/stopped/restarted independently and PC&sup2; will use submission timestamps based on the clock values at each site to compute overall scoring results.

## Manual Clock Control

Configuring the contest clock is done via the **Configure Contest > Times** tab on the [[Administrator Client]].  Selecting a site row in the **Times** table and pressing the **Edit** button will display the following _Edit Contest Time_ dialog:

[[/images/EditTimeScreen.png]]

Entering the desired values for **Contest Length**, **Current Elapsed Time**, and **Current Remaining Time** and then clicking **Update** will set the contest clock to the specified values (but will not start it).  Note: the **Update** button will not work if the time values are not consistent; for example, it must be the case that the sum of **Elapsed Time** and **Remaining Time** equals **Contest Length**.

Note that the above dialog also contains a **Stop contest automatically** checkbox; checking this will cause the contest to stop when the contest clock counts down to zero (leaving it unchecked allows the contest to continue running, meaning that teams can continue to send in submissions).  

Once the contest clock values are set, pressing the "Start" button on **Configure Contest > Times** screen starts the contest by starting the contest clock running (counting down). The contest clock can be manually stopped by pressing the "Stop" button on the same screen.  The **Start All** and **Stop All** buttons on that same screen can be used to simultaneously control the clocks at all sites in a [Multi-Site contest](https://github.com/pc2ccs/pc2v9/wiki/Multi-site-Support) contest.

A typical use of manual contest clock start/stop is when it is desired to insert a "break" into the contest -- for example, a lunch or snack break during which time the contest is considered "suspended".  No time elapses on the contest clock during the time the contest is stopped; when teams return from the break and the contest clock is started again the contest clock has exactly the same "remaining contest time" as it had at the moment it was stopped, regardless of how much real time elapsed in the mean time.

## Automated Starting of the Contest Clock

### Setting up Automated Start

A PC&sup2; contest can be configured to “automatically start” when a specified date/time has arrived.  Automatic starting is handled via the combined action of several different classes. This is done using the same **Configure Contest > Times**  

To begin with, classes `ui.AdministratorView` and `ui.ServerView` both add instances of class ui.ContestTimesPane to the “Times” tab in their respective JTable displays.  ui.ContestTimesPane displays a grid with one row for each site in the contest, along with a set of buttons for managing “time” at whichever site row in the grid is currently selected.  One of the buttons is “Edit”, which supports editing of the time information for the selected site by popping up a new instance of class ui.EditContestTimeFrame containing an instance of class ui.EditContestTimePane, which looks like the following:
If the user enters a future date and time in the “Scheduled Start Time” field, checks the “Start Contest Automatically” box, and clicks “Update”, the following things related to automatic contest starting happen in method handleUpate()  (that is, the Action handler for the Update button) in class EditContestTimePane:

