# Initial game concept and development plan
This issue will be used as the initial high level plan for my Mobile Game Development project. The plan will be updated as the concept develops and decisions are made. I will then use my Kanban board as my working checklist, where this overall plan is broken down into smaller development tasks. 

## Game Concept 
Working Title: Above and Below 

Genre: 2D Puzzle-Platformer

Concept:
Above & Below is a 2D mobile puzzle platformer where players navigate obstacles by switching between the surface and an upside down underground environment. 

Players can explore the surface freely but activating the Flip ability transfers them underground, where they walk upside down along the underside of the same ground. 

Once underground, a countdown timer begins, giving players a limited amount of time to navigate obstacles, collect items or activate switches before automatically returning to the surface. 

As players progress, levels will introduce increasingly challenging obstacles and puzzles that require careful planning, quick reactions and strategic use of the flip ability. 

### Level structure & progress saving:

The game will feature multiple short, progressively challenging levels designed for quick mobile play sessions. Each level will introduce new obstacles, puzzles or combinations of existing mechanics. 

Player progression will be saved locally, allowing completed levels and unlocked content to remain available after closing and reopening the game. The game will also use checkpoints where appropriate to prevent players from having to restart an entire level after failing a timed underground challenge. 

The game will account for interruptions such as incoming calls or switching applications by pausing gameplay when the application loses focus, where supported and preserving saved progression. 

## Intended Audience
The game is aimed primarily at casual mobile players aged approximately 12 and above who enjoy puzzle solving, platforming and short gameplay challenges. It is designed for players who enjoy accessible controls while still wanting increasingly challenging levels that test their timing, problem solving and reactions. 

## Target Platform 
Above & Below is being developed primarily for IOS devices, with the possibility of expanding to Android in the future.
iOS has been selected because i have access to an iPhone for testing and evaluating the games design and usability. Development will take place in Unity on Windows, with access to mac0S and XCode required for building and testing the game directly on an iPhone. 

## Device Orientation
The game will use landscape orientation to provide a wider view of the environment, allowing players to see upcoming obstacles and plan when to switch between the surface and underground areas. 

Landscape orientation also provides space for touchscreen movement controls, the flip button and the underground countdown timer without unnecessarily obstructing the gameplay. 

The interface will be designed to accommodate different screen sizes and iPhone safe areas. 

## Core Gameplay Loop
1. Start a level: The player begins above ground, where they can move freely, explore the environment and identify obstacles.
2. Plan a Route: Players assess the obstacles ahead and decide when to use the flip ability to access the underground area.
3. Flip Underground: Activating the flip ability transfers the character to the underside of the ground, where they move upside down along the ceiling. An 8 second countdown begins immediately.
4. Complete Timed Challenges: While underground, players must navigate obstacles, collect required items or activate switches before the timer expires. 
5. Return to the surface: When the countdown reaches 0, the character automatically returns above ground. If the return position is unsafe, the player respawns at the latest checkpoint and must retry the challenge. 
6. Complete the level: Players use the flip mechanic strategically to overcome obstacles, complete the required objectives and reach the level exit. 
7. Unlock the next level: Completing a level unlocks the next challenge. Progress is saved locally, allowing players to return to previously unlocked levels after closing the game. 

Gameplay Progression:
The game will feature multiple short levels that gradually introduce more challenging obstacles, timed sections and puzzles. This structure is designed to encourage quick mobile play sessions while rewarding planning, timing and problem solving. 

## Touch controls
Above & Below will use touchscreen controls designed for landscape mobile gameplay. 

Movement Controls:
- Left and right on screen buttons will allow players to move horizontally across the level
- Players will be able too hold a movement button for continuous movement. 

Flip Ability:
- A dedicated flip button will allow players to switch from the surface to the underground are
- When activated, the character will move to the underside of the ground and become upside down 
- The underground countdown will begin immediately and the player will automatically return to the surface when the timer expires. 

Additional Controls:
- A pause button will allow players to temporarily stop gameplay
- A menu button will allow players to restart levels, select unlocked levels and navigate between screens 

Control Design:

Movement buttons will be positioned towards the bottom left of the screen, with the Flip button towards the bottom right. The layout will support simultaneous touches, allowing players to move and activate the Flip ability without releasing the movement controls.

## Mobile Specific Feature

### Responsive Mobile Interface:

The games interface will be designed for landscape iPhone screens, with controls, timers and menus positioned to remain accessible across different screen sizes and safe areas. 

### Automatic Pause On Interruption:

The game will aim to pause automatically when the application loses focus, such as when a player receives a call or switches to another application. This will prevent the underground countdown from continuing while the player is unable to interact with the game. 

### Local Progress Saving:

Completed levels and unlocked content will be saved locally on the device , allowing players to close the game and return later without losing their progression. 

### Short Gameplay Sessions:

The game will feature multiple short levels designed for mobile play, allowing players to complete challenges without needing long, uninterrupted sessions.

### Touch Input System:

Unity's input system will be used to support touch screen interactions, including simultaneous movement and flip inputs.

## Initial Scope 

### Core Features (Must-Have):

- A playable 2D character with left and right movement.
- A Flip ability that allows the player to switch between the surface and upside-down underground gameplay.
- A countdown timer that activates only when the player is underground.
- Automatic return to the surface when the timer expires.
- Obstacles, collectibles and interactive switches.
- Multiple short levels with increasing difficulty.
- Touchscreen controls designed for landscape mobile gameplay.
- A level completion system with locally saved progress.
- Basic menus, including Start, Pause, Restart and Level Selection.

### Additional Features (If Time Allows):

- Moving obstacles and more advanced environmental puzzles.
- Different underground time limits depending on the level.
- Visual effects and animations when switching between areas.
- Sound effects and background music.
- Collectible rewards or optional challenges.
- Improved character animations and environmental details.

### Minimum Playable Version:

The initial prototype will focus on one playable level demonstrating horizontal movement, the Flip ability, the underground countdown and a simple obstacle.

Additional levels, progression saving and visual improvements will be developed after the main gameplay mechanic is functioning correctly.

## Rough Development Plan

### Phase 1 — Concept & Project Setup (High Priority)

- Finalise the game concept, target audience and platform.
- Create the Unity project and connect it to GitHub.
- Configure the project and version control.
- Create initial mobile interface wireframes.

### Phase 2 — Core Gameplay Prototype (High Priority)

- Implement horizontal character movement.
- Develop the Flip ability and upside-down movement.
- Implement the underground countdown timer.
- Test automatic return to the surface.
- Create a basic obstacle to test the gameplay mechanic.

### Phase 3 — Mobile Controls & Interface (High Priority)

- Implement touchscreen movement and Flip controls.
- Create the underground countdown display.
- Develop a responsive mobile interface.
- Add pause, restart and menu functionality.

### Phase 4 — Level Design & Progression (Medium Priority)

- Create multiple short levels with increasing difficulty.
- Add obstacles, collectibles and interactive switches.
- Implement level completion and unlocking.
- Add local progress saving and checkpoints.

### Phase 5 — Testing & Refinement (Medium Priority)

- Test movement, collision detection and Flip functionality.
- Evaluate the underground timer and adjust difficulty.
- Test touchscreen controls and interface layouts.
- Identify and fix bugs.
- Gather feedback and improve gameplay.

### Phase 6 — Polish & Final Submission (Medium Priority)

- Improve visual presentation and animations.
- Add sound effects and background music.
- Optimise the game for mobile performance.
- Complete the development portfolio.
- Prepare the final playable build and submission evidence.

### Project Management:

GitHub Issues and a Kanban board will be used to organise tasks, track development progress and record completed work. Meaningful commits will be made throughout development to document changes and demonstrate progress.

## Risks / Possible changes 

1. Gravity Switching & Collision Detection

-  Implementing the Flip ability may create issues with character positioning, collisions and movement when upside down.

Mitigation: Develop and test the mechanic in a simple prototype before introducing complex environments or obstacles.

2. Underground Timer & Automatic Return

- The player may return to the surface in an unsafe position when the countdown expires.

Mitigation: Implement safe return checks and checkpoints to prevent players becoming trapped or repeatedly failing unfairly.

3. Mobile Touch Controls

- Touchscreen movement and Flip controls may be difficult to use simultaneously or may obstruct the gameplay area.

Mitigation: Create interface wireframes, test different button placements and refine the layout through playtesting.

4. iOS Build & Device Testing

- Developing on Windows may make building and testing directly on an iPhone difficult because iOS deployment requires access to macOS and Xcode or an appropriate build service.

Mitigation: Investigate university Mac facilities or alternative build options early. Test core mechanics in the Unity Editor while arranging physical-device testing.

5. Project Scope & Time Management

- Developing multiple levels, gameplay systems and mobile features may become difficult within the available coursework timeframe.

Mitigation: Prioritise the core gameplay mechanics and a minimum playable version before implementing additional features. Use the Kanban board to manage tasks and monitor progress.

6. Saving Player Progress

- Saving unlocked levels and handling interruptions may introduce bugs or cause progress to be lost.

Mitigation: Implement a simple local saving system, test persistence after restarting the application and verify that gameplay pauses appropriately when the application loses focus.

## Notes /  Changes 
Any important decisions or changes to the original concept will be recorded here during development. 
