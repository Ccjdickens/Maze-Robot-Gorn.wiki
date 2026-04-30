Errors Hit:
Robot not stopping in time when an obstacle was within the threshold distance.

Inconsistent ultrasonic readings causing false positives and missed obstacles.

Turn angle too small, causing the robot to clip or graze obstacles instead of fully avoiding them.

Robot failing to resume forward motion after successfully avoiding an obstacle.

Set a clear distance threshold so the robot knows exactly when something is “too close”.

Added a quick-stop behavior so the robot immediately halts when an obstacle enters that range.

Adjusted the turn angle so the robot makes a big enough turn to actually avoid the obstacle instead of brushing past it.

Added a check for a clear path so the robot only moves forward again when the area in front is safe.

Cleaned up the state transitions so the robot smoothly switches between moving, avoiding, and resuming without getting stuck.

Changes Made:
Set a clear distance threshold so the robot knows exactly when something is “too close”.

Added a quick-stop behavior so the robot immediately halts when an obstacle enters that range.

Adjusted the turn angle so the robot makes a big enough turn to actually avoid the obstacle instead of brushing past it.

Added a check for a clear path so the robot only moves forward again when the area in front is safe.

Cleaned up the state transitions so the robot smoothly switches between moving, avoiding, and resuming without getting stuck.

Expected Result:
The robot moves forward normally while constantly checking the distance in front of it.

When something gets too close, the robot stops right away instead of drifting forward.

After stopping, it makes a large enough turn to safely steer around the obstacle.

Once the path in front is clear again, the robot goes back to cruising without hesitation.

Overall, the robot should navigate smoothly, avoid collisions, and stay on track through the maze.

Lessons Learned:
How important it is to tune the ultrasonic sensor so the robot reacts at the right moment.

That stop timing matters. Even a small delay can cause the robot to bump into things.

How adjusting the turn angle changes the robot’s ability to recover and continue its path.

A better understanding of how to design clean state transitions so the robot doesn’t get stuck switching behaviors.

The value of having clear acceptance criteria (distance, stop time, turn angle) because they make testing and debugging way easier.
