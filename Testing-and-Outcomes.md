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

### Exit Behavior -- Omar Moustafa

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
