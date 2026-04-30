### Line Following - Chloe Dickens

**Errors Hit:**
- Robot turning too far when it came to turning.
- Having the code run for more than 5 seconds. 
- The robot would sometimes keep going in a straight line when it was supposed to turn.

**Changes Made:**
- Added a loop, which allows the bot to keep following the line. The loop is the `CRUISE` state.
- Adjusted the errors and corrections, letting the bot turn right.


**Expected Result:**
- Robot continues to stay to the right of the line, following it until the end of the course.
- The robot will use the line as a way to move, traversing the maze via the line.
- The robot will only stop when detecting an object; otherwise will keep following the line.
- If the robot makes a mistake, it will correct itself promptly.

**Lessons Learned:**
- Using the robot’s sensors to understand where the line would be.
- A good understanding of binary numbers.
- How to code a robot to follow a line precisely.

------

### Pushing Object - Joshua Parker

**Errors Hit**:  
- Not moving forward
- Not moving & pushing simultaneously
- Not returning to the original Position

**Changes Made**:
- Added moving code before pushing
- Edited moving and turning to work as one function
- Reversed all behaviors

**Final Result**:
- Robot detects objects within 30cm
- Robot turns around and pushes the object out of the way
- Robot returns to its original position

**lessons learned**:
- How to operate move and turn 
- Better understanding of mbot movement conditions
- Fine-tuning distance behaviors for mbot

------

### Sample Retrieval - Joshua Parker

**Errors Hit**:  
- Not getting close enough to push
- Not running dance behavior
- Not ending after completion

**Changes Made**:
- Move the bot closer to the sample before calling push
- Adjusted dancing code to run after the robot is properly positioned
- Added break statement

**Final Result**:
- Robot detects red object
- Robot ensures it's in object range
- Robot turns around and pushes the object out of the way 
- Robot returns to its original position
- Robot spins and flashes lights
- Robot plays an audio jingle
- Robot end behavior

**lessons learned**:
- How to adjust positioning
- Learning how to define behaviors on color-related instances
- Working with audio commands

---

### Exit Behavior - Omar Moustafa

**Errors Hit**:

* Robot did not stop immediately after detecting the exit
* Robot continued executing previous behaviors after reaching the exit
* No clear indication that the mission was completed

**Changes Made**:

* Added a condition to detect yellow color as the exit
* Added commands to stop all movement and active behaviors
* Added mission completion feedback with display and sound

**Final Result**:

* Robot detects the yellow object as the insertion/exit point
* Robot completely stops all movement and behaviors
* Robot displays "MISSION COMPLETED" and plays a sound

**lessons learned**:

* Importance of defining a clear exit state in the FSM
* How to properly stop all active behaviors
* How to provide visual and audio feedback for completion

-----

## Identifying Object - Tyler Donahoe

**Errors Hit:**
- Camera returning incorrect or null color values
- Overall Structure of the Repo causing problems 
- Non-target objects triggering incorrect responses

**Changes Made:**
- Added `isTargetObject()` method to compare detected color against predefined criteria
- Added `stopAllBehaviors()` before scanning to ensure accurate color detection
- Implemented `handleDetectedObject()` with a switch statement to handle all 4 object types

**Expected Result:**
- Robot detects objects within 15cm using the ultrasonic sensor
- Robot stops all behaviors and uses the camera to identify the object's color
- Robot correctly identifies the red cup as the target sample and triggers retrieval
- Robot ignores non-target objects and resumes cruising

**Lessons Learned:**
- How to use the camera sensor to detect and compare object colors
- Better understanding of the Finite State Machine and how states transition
- How to structure behavior-based logic