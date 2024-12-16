# General Description and Concept
## General Description
![Arena Map](https://github.com/kirkya99/AMR_Turtlebot3_Challenge/blob/master/image-1.png)
The robot has the task of moving towards known specific goals in an sensible order. First it has to move towards all points in the easy zone before it moves towards the wall opening into the hard zone. There it orients itself with the opening. The robot moves then forward until it has reached the desired goal which is the opening to the hard zone.
The next and last step is the movement to the remaining goals in the hard zone.

## Concept
The concept of my idea was to structure the code in three parts for three different tasks and make the data input as easy as possible.
The code has therefore the three following tasks in the stated direction:
1. Moving in the easy zone and visiting each goal there
2. Moving towards the helper goal with move base and then manually driving the robot into the hard zone
3. Moving in the hard zone and visiting each goal there.
## Order of moving towards the goals
My strategy for the order in which the goals are visited was to always move towards the currently closests goals because this gave me the chance of avoiding crossing paths with other robots as best as possible. Here is an example for the case that the list would be unordered (the goal order would be from goal 1 to goal 10):\
The robot starts on the the outer left starting position in the competition and it has to move towards the first goal because this goal is the first which wil be send to the action server. The problem here is now that the other four robots want to move as well to this goal or towards the second goal. This means that there are four robots which my robot will now have to avoid to hit as well as moving towards the first goal in the 30 second timelimit of the `move_base_controller`.\
The solution for this is to always move towards the closest goal which will from the starting point from the previous example the second goal because it is closer than the first goal and therefore avoid the other robots because it does not have to move through an tight passage between the center obstacle and the wall behind the starting area.

This strategy is also applied after the successful visit of each goal. In the continuation of the previous example will the robot next move towards goal three or four? The testing of the algorithmn have shown that the robot moves first towards the fourth goal before it moves towards the third goal from the fourth goal because the fourth goal is closest to the fifth goal and the third goal is closest the the fourth goal.
## Recovery strategy for the reaction to blocked goals
The robot will always move towards the first goal in the goals list. If this goal or the path towards this goal is blocked or not available, it will then move towards the next goal before reattempting the visit the first goal again.\
If the robot has then reached the currently selected goal, the selected goal will be removed from the list. This ensures that an goal may only be visited once and not multiple times which could cause an penalty.\
The code has 30 second timeout for moving towards the goal which means that the robot has 30 seconds time from the movement the goal is send to the action server to reach the goal. If the goal had been not reached within the time limit, the robot will attempt to move towards the next goal.