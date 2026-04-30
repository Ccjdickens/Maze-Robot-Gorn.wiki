## Maze Robot FSM

<img width="913" height="563" alt="image" src="https://github.com/user-attachments/assets/48db70a4-34e9-4c1d-8ca2-a72acdaf74a5" />

### State Descriptions
- **CRUISING**: Robot moves forward, following the wall until detecting an object.
- **IDENTIFY_OBJECT**: Robot identifies the type of object (movable, immovable, or sample) to determine the course of action.
- **AVOID_OBJECT**: Robot avoids an immovable object and returns to cruising. 
- **PUSH_OBJECT**: Robot pushes a movable object and returns to cruising.
- **COLLECT_SAMPLE**: Robot runs sample retrieval behavior and returns to cruising.
- **MISSION_COMPLETED**: Robot completes its mission and ends all behavior.