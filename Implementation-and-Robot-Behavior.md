# Implementation and Robot Behavior
## Implementation
The code was implemented with five different classes in four different files.

The first file `goals.py` had the classes `Goal` and `GoalsList` and is therefore responsible for the tasks related to the goals like reading the glaos from the yaml-file. It then saves them in a list of the class `Goal` as well as sorting the list after each goal was reached as well as the removal of the goals upoin reaching them.

The next file `move_base_controller.py` has the class `MoveBaseController` and is responsible of transmitting the current goal data to the move_base action server. This class also returns if the goals has been reached in time or not and gives `GoalsList` the ability to react to the current *move_base* result.

The third file `manual_control.py` has the class `ManualControl` which is resonsible of moving the robot into the hard zone and it utilizes the `ManualControl` class to move the robot into position for this task.

The last file is the `main.py` with the Main class which utilizes the `ManualControl` and `GoalsList` classes and is therefore responsible for the robot control. 
```mermaid
classDiagram
    class Main {
        +operate_robot()
        -goals_list: GoalsList
        -manual_control: ManualControl
    }

    class GoalsList {
        +amcl_pose_callback(msg)
        +read_goals()
        +navigating_easy_zone()
        +navigating_hard_zone()
        +get_point_six()
        +remove_easy_zone_point(index)
        +remove_hard_zone_point(index)
        +sort_easy_zone_list()
        +sort_hard_zone_list()
        +get_distance_to_current(goal)
        -point_four: Goal
        -point_six: Goal
        -current_position: Goal
        -easy_zone_list: list
        -hard_zone_list: list
        -combined_list: list
        -move_base_controller: MovebaseController
        -total_reward: float
    }

    class MovebaseController {
        +feedback_callback(feedback)
        +move_base(goal)
        +move_into_hard_zone()
        -client: SimpleActionClient
        -goal: MoveBaseGoal
        -duration: int
    }

    class ManualControl {
        +laser_scan_callback(laser_scan)
        +amcl_pose_callback(msg)
        +move_forward()
        +turn_right()
        +stop_robot()
        +enter_hard_zone(point_six)
        +check_orientation()
        -infinity: float
        -move_base_controller: MovebaseController
        -vel_pub: Publisher
        -position: Pose
        -orientation: Quaternion
        -front: float
        -left_front: float
        -left: float
        -left_aft: float
        -right_front: float
        -right: float
        -right_aft: float
        -twist: Twist
        -FORWARD: str
        -IDLE: str
        -STATUS: str
        -sensor_max_range: float
        -start_point: Goal
        -end_point: Goal
    }

    class Goal {
        -x: float
        -y: float
        -orientation: float
        -reward: float
        -zone: str
    }

    Main --> GoalsList
    Main --> ManualControl
    GoalsList --> MovebaseController
    ManualControl --> MovebaseController
    GoalsList --> Goal
```
## Robot Behavior
### The general movement behaviour of the robot
In the following flowchart is the general behaviour of the robot displayed:
```mermaid
flowchart TD
    a[Robot launch]
    a --> b{Any points\n left in the\neasy zone?}
    b --> |yes| c(Drive to selected point\n in the easy zone)  --> b
    b --> |no| d(Move into the hard zone) 
    d --> e{Any points\n left in\ the hard zone?}
    e --> |yes| f[Drive towards the points in the hard zone] --> e
    e --> |no| g(All points have been reached)
```
In the flowchart are three main steps visible. Theses are the following three steps which will later in this Wiki page be explained in more detail.
* [Moving in the easy zone](#movement-specific-behaviour-for-the-easy-and-hard-zone)
* [Moving through the wall opening into the hard zone](#movement-behaviour-for-maneuvering-through-the-wall-opening-into-the-hard-zone)
* [Moving in the hard zone](#movement-specific-behaviour-for-the-easy-and-hard-zone)

### Movement specific behaviour for the easy and hard zone 
The steps for moving in the easy and hard zone are same steps which are shown in this diagram:
```mermaid
flowchart TD
    a[Start navigation]
    a --> b(Sort list after the distance\nbetween the current location and the goal location)
    b --> c(Select the first goal in the sorted list)
    c --> d{Any goal left\nin the list?}
    d -->  |yes| e(Move towards selected goal)
    e --> f{Point has been reached?}
    f -->  |no| g(Select next goal from list)
    g --> d
    f --> |yes| h(Remove the currently\nselected goal from list)
    h --> i(Resort the list in relation to the current distance to the goals)
    i --> j(Select current first goal entry)
    j --> d
    d --> |no| k[All points in the current\n zone have been visited]
```

### Movement behaviour for maneuvering through the wall opening into the hard zone
This part of the final competition was the most difficult part because move_base was here to inaccurate to be of use. The problem of the inaccuracy here was that while the robot fits through the opening without a problem, the code recognized the opening as too small and moved into an endless loop of moving towards the opening, correcting its direction and moving towards the opening like displayed in the following flowchart.
```mermaid
flowchart TD
    a[Start] --> b(Moving towards\nthe opening)
    b --> c{Path through\nopening found?}
    c --> |no| d(testing out new orientation with the opening) --> b
    c --> |yes| e[Path into hard zone found]
```
The solution for this problem was to move the robot towards an helper goal in front of the opening, then to orient the robot with the opening correctly with the final step of manual moving forward until the robot has reached the desired goal.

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

The final result of this algorithmn is also shown visually in the folloing image.
![alt text](image.png)
* The drawing in red are the actions performed by move_base
* The drawing in blue are actions performed by manual control 
The robot did move here from its starting point (red robot drawing on the right side) towards the helper goal directly right of the sixth goal (blue robot drawing). From here moves the robot forward manually until it has reached the sixth goal. From here on the control will again be with the move_base_controller where the robot drives towards the seventh goal in the arena.