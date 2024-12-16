# Future Work
## Orientation Improvement
I would have liked to attempt different strategies for moving into the hard zone.\
The first strategies would be improvements of the turning inaccuracy where I made different attempts to fix it without success.\
Another strategy which I had in mind but discarded was the *follow the wall* algorthmn from the [Tier 2](https://fbe-gitlab.hs-weingarten.de/stud-amr/2023-ws-amr/fs-213804_tier2). I would have adapted this by moving towards the goal four and parallel to the wall and finally following it into the hard zone by keeping the wall distance small.\
This would have different problems like the turning angle when the robot moves into the hard zone because my robot had in the Miniproject in [Tier 3](https://fbe-gitlab.hs-weingarten.de/stud-amr/2023-ws-amr/fs-213804_tier3) an turning angle which was too big for the small wall opening of the competition arena.
## An recovery strategy for the case that only one goal is left in the list but his goal is blocked
I had during the final competition an idea for the extension of my blocked path recovery strategy which included the case when only one goal was available in my list but this goal would be blocked like it was the case for my robot in all three attempts in the second participation. The strategy included an return to the start area before returning to the last available goal. I hoped that in the time when my robot moved towards the start area and then returned towards the last goal that the deadlock at that goal would be resolved by the reset of a blocking robot by the competitor or that one moved towards another goal.
## The difficult goals in the hard zone
The last problems of the competition were not of an real importance for me bacause I had to first have a secure chance of even reaching the hard zone before I thought of attempting of moving towards the goals seven or eight which looked like the most difficult from the other competitors.
An possible idea for this would have been to again create helper goals in front of seven and eight and move then forwards until the desired goals had been visited.\
After a waiting period of about 2 seconds I would have manually moved the robot backwards until it reached the helper goal again. Then I would have returned the control to the GoalsList again.
## An extension of the manual control algorithmn for entering the hard zone
I had described in the [here linked section](Problems-and-Solutions.md/#the-robot-did-not-orient-correctly-with-the-wall-opening) that my robot often drove against the wall to the left or right of the robot. The problem occured while using the following algorithmn.
```mermaid
flowchart TD
    a[Start] --> b(Moving to helper goal)
    b --> c{Wall opening is directly\nin front of the robot?}
    c --> |no| d(Turn the robot right) --> c
    c --> |yes| e(Stop the robot movement)
    e --> f{Has the robot reached\n the desired goal?}
    f --> |no| g(Move the robot forward) --> f
    f --> |yes| h(Stop the robot movement)
    h --> i[Desired goal has been reached]
```
The solution for the driving against the wall problem would be to recoginize that the wall is in front of the robot and too close with the reaction of returning to the helper goal from where the manual movement would happen again. This would then be repeated until the robot has entered the hard zone.\
This extension of the algorithmn is shown in the following diagram.
```mermaid
flowchart TD
    a[Start] --> b(Moving to helper goal)
    b --> c{Wall opening is directly\nin front of the robot?}
    c --> |no| d(Turn the robot right) --> c
    c --> |yes| e(Stop the robot movement)
    e --> f{Has the robot reached\n the desired goal?}
    f --> |no| g{Distance to\nwall is smaller\nthan 20 cm?} --> |yes| b
    g --> |no| h(Move the robot forward) --> f
    f --> |yes| i(Stop the robot movement)
    i --> k[Desired goal has been reached]
```