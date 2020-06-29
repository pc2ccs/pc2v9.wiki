## Overview

The PC&sup2; [Web Team Interface](https://github.com/pc2ccs/pc2v9/wiki/Web-Team-Interface-Implementation) (consisting of the [WTI-API](https://github.com/pc2ccs/pc2v9/wiki/WTI-API-Project-Implementation-Details) and [WTI-UI](https://github.com/pc2ccs/pc2v9/wiki/WTI-UI-Project-Implementation-Details) projects) did not originally include a _scoreboard_ (that is, there was no way in the original WTI project for teams to view the current contest standings).  A subsequent effort added a **Scoreboard** link to the WTI-UI team interface, along with adding support for obtaining the current contest standings via the WTI-API.

The WTI-API specification includes an endpoint **/api/contest/scoreboard** on which clients can make HTTP requests to obtain current scoreboard standings. The single authoritative source for computing current contest standings in a PC&sup2; system is the class `core.scoring.DefaultScoringAlgorithm`.  The WTI-API `ContestController` creates an instance of `DefaultScoringAlgorithm` during WTI-API startup; this instance is used by the **/scoreboard** endpoint to obtain updated standings whenever they are requested. The `DefaultScoringAlgorithm` instance is set to _**obey freeze**_ mode, meaning it will (only) return results which respect any configured "scoreboard freeze period".

The WTI-UI project contains an [Angular module](https://angular.io/guide/architecture-modules) named **AppHeaderComponent** which, together with its HTML template file **app-header.component.html**, defines the "links" displayed at the top of the WTI-UI screen (see [[WTI UI Angular Project Structure]] for details on Angular and the overall structure of the WTI-UI Angular implementation.)  The WTI-UI Angular module **AppRoutingModule** arranges that when the "Scoreboard" link is clicked, control is transferred to an Angular module named **ScoreboardModule**.

**ScoreboardModule** declares a single component named **ScoreboardPageComponent**, which is defined as a Typescript class in file **app/modules/scoreboard/components/scoreboard-page.component.ts**.  The **ScoreboardPageComponent** class is injected with (that is, has access to) an implementation of WTI-UI class **IContestService**, and it implements Angular interfaces `OnInit`, `OnDestroy`, and `DoCheck`.

The Angular `onInit` interface method (which is named `ngOnInit`, following Angular conventions of prepending `ng` to all interface method names) invokes the **IContestService**'s `getStandings()` method, which returns a JSON string containing the current contest standings.  `getStandings()` converts the JSON standings into an array of rows, each representing the scoreboard standing for a single team.  This array, called `teamStandings`, is iterated over by an `*ngFor`directive in **scoreboard-page.component.html**, which causes each row of the standings to appear in the HTML page displayed by **ScoreboardPageComponent**.

## Standings Caches

Current standings are cached by both the WTI-API (server-side) and the WTI-UI (client-side) code, and both sides maintain flags indicating whether their cached copies are "current"; these flags are cleared whenever an event occurs which (potentially) changes the standings -- that is, whenever the `ContestController`s `ScoreboardChangeListener` receives a "potential-standings-change-event" callback.

When such a callback occurs, the `ScoreboardChangeListener` invokes a method `markStandingsNotCurrent` in the `ContestController`.  This method sets the WTI-API `ContestController`'s _standingsAreCurrent_ flag to false (indicating that the WTI-API cached copy of the standings is no longer current), and then sends a **Standings** message to the client websocket of every logged-in team.  This message causes the WTI-UI client-side browser code for each team to mark _it's_ standings cache as "not current".

When a team clicks on their **Scoreboard** link the WTI-UI client-side (browser) code checks to see if the client-side cache is current, and if so displays the cached standings without contacting the WTI-API. However, if the client-side cache has been marked "no longer current", the WTI-UI code instead issues an HTTP request to the **/scoreboard** endpoint on the WTI-API server side, requesting a current copy of the standings. 

When the WTI-API gets a client request for standings (because the client has become aware that its cached copy is no longer current), the WTI-API checks its flag to see if _its_ cached standings are current, returning the cached copy if so.  If the WTI-API gets a request for standings and its cached copy is _not current_, it first updates its cache by requesting current standings from its `DefaultScoringAlgorithm` instance and then returns the (updated) standings (while also caching them for future use).

Utilizing the above caching scheme minimizes calls to the computationally-expensive `DefaultScoringAlgorithm.getStandings()` method:  standings are only actually computed if an event which could potentially change the standings has occurred _and_ someone asks for the standings.  Note that _many_ consecutive "potentially-standings-changing-events" can occur under this scheme without the standings being constantly recomputed; new standings are calculated _only_ when there has been a change-event _and_ a client subsequently requests updated standings.

## Dynamic Scoreboard Updates

Taken together, the above describes how a client can obtain a current copy of the scoreboard standings at any time, using caching to avoid recomputing standings unnecessarily.  However, it does not provide direct support for _dynamically-updating_ scoreboards.  That is, if a client wishes to show a scoreboard which automatically updates on every scoreboard change, the above by itself would only support this by having the client continually poll to obtain new standings every time some potentially-standings-changing event occurs; there is no direct support for "pushing scoreboard updates" to clients (only for notifying clients that scoreboard standings may have changed), nor for updating standings only when they are actually being viewed.  This means clients might waste tremendous amounts of time fetching updated standings even when the user was not actively looking at the current standings.

Circumventing this problem is in essence a client-side issue, and it is solved in the WTI project on the WTI-UI side.  See [[WTI UI Scoreboard Implementation]] for details on how dynamic scoreboard updates work.

## Additional Notes

* The **ScoreboardPageComponent** assumes that the JSON standings returned by the **IContestService**'s `getStandings()` method are already in sorted order.  That is, **ScoreboardPageComponent** simply displays the team standings rows in the order received from `getStandings()`.  Arguably, **ScoreboardPageComponent** should apply a sorting filter to the resulting array prior to allowing `*ngFor` to render them on the HTML page.
## See Also

* [[WTI API Scoreboard Implementation]]
* [[WTI-API Implementation]]
* [[WTI UI Angular Project Structure]]