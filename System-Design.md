# Finite-State Machines

## Maze Robot FSM

image here

### State Descriptions
- **CRUISING**: Robot moves forward, following the wall until detecting an object.
- **IDENTIFY_OBJECT**: Robot identifies the type of object (movable, immovable, or sample) to determine the course of action.
- **AVOID_OBJECT**: Robot avoids an immovable object and returns to cruising. 
- **PUSH_OBJECT**: Robot pushes a movable object and returns to cruising.
- **COLLECT_SAMPLE**: Robot runs sample retrieval behavior and returns to cruising.
- **MISSION_COMPLETED**: Robot completes its mission and ends all behavior.