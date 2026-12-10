## Introduction

Physical device testing was carried out throughout the development of Above & Below to evaluate gameplay functionality, mobile compatibility and user interface responsiveness.

The game was tested on an iPhone 17 using multiple iOS builds generated between November and December 2026. Testing identified several differences between the Unity Editor and the physical device, allowing faults to be investigated, corrected and retested throughout development.

## Device Specifications

| Specification | Details |
| --- | --- |
| Device Model | iPhone 17 |
| Operating System | iOS 26.6.2 (December testing) |
| Screen Resolution | 1206 × 2622 pixels |
| Landscape Resolution | 2622 × 1206 pixels |
| Aspect Ratio | Approximately 19.6:9 in landscape |
| Platform | iOS |
| Testing Period | 14 November - 9 December 2026 |
| Testing Method | Physical device testing |
| Latest Tested Build | #136 |

## Physical Device Testing Record

### November Testing

| Device / OS | Test Case | Expected Result | Actual Result | Fault | Action Taken | Status |
| --- | --- | --- | --- | --- | --- | --- |
| iPhone 17 | Application installation and launch | The iOS build installs and launches successfully. | The application required Developer Mode before it could launch. | Device configuration requirement. | Enabled Developer Mode and successfully launched the application on 14 November. | Pass after configuration |
| iPhone 17 | Touch movement | Player moves using the on screen directional buttons. | Movement worked on the physical device on 14 November. | None affecting movement functionality. | No functional changes required. | Pass |
| iPhone 17 | Touch control accessibility | On screen buttons are appropriately sized and comfortable to press. | Buttons were too small and difficult to press during initial testing on 14 November. | Insufficient touch button size. | Identified the need to improve button sizing. Touch controls were successfully used during subsequent December testing. | Pass on later testing |
| iPhone 17 | Landscape gameplay | Gameplay displays in landscape orientation. | Gameplay was displayed in landscape during initial device testing. | None identified during this test. | No action required. | Pass |
| iPhone 17 | Player visibility | Player is visible when the level loads. | On 16 November, the character was initially invisible but appeared after pressing Flip. | Player visibility and positioning issue. | Investigated the player spawn position and camera configuration. Updated the scene and successfully retested the build. | Pass after fix |
| iPhone 17 | Ground collision | Player lands on the ground without falling outside the level. | On 16 November, the player continuously fell after switching between worlds. | Ground collision configuration. | Separated the visual forest tilemap from the ground physics by retaining the original ground collider. Successfully retested on the device. | Pass after fix |
| iPhone 17 | Player spawning | Player spawns in the correct position when entering the level. | The updated forest environment caused issues with the player's initial position and visibility. | Spawn configuration required adjustment. | Adjusted the spawn position and retested on 16 November. | Pass after fix |
| iPhone 17 | World flipping | Player switches between worlds and remains within the playable environment. | Flipping initially caused the player to fall continuously in either direction. | Ground collision issue affecting the flip mechanic. | Corrected the ground configuration and confirmed that flipping worked in the updated build on 16 November. | Pass after fix |
| iPhone 17 | Portrait rotation warning | A warning appears when the device is held in portrait during gameplay. | The warning appeared, but its background had gaps around the edges and the text was too small. | Rotation warning layout required adjustment. | Increased the panel coverage and adjusted the text size. Successfully retested on 16 November. | Pass after fix |

### December Testing

| Device / OS | Test Case | Expected Result | Actual Result | Fault | Action Taken | Status |
| --- | --- | --- | --- | --- | --- | --- |
| iPhone 17 / iOS 26.6.2 | Touch controls | Movement, jumping and flipping remain functional in the updated build. | All gameplay controls worked during Milestone 3 testing. | None. | Retested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Simultaneous touch inputs | Player can move and jump simultaneously using the on screen buttons. | Both inputs worked together. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Underground countdown | Timer decreases underground and retains the remaining time above ground. | Countdown behaved as intended. | None. | Initially tested in Unity on 3 December and subsequently tested on the physical device on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Level completion | Level Complete panel appears when the player reaches the finish flag. | Level Complete panel appeared successfully. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Continue to Level 2 | Pressing Continue loads Level 2 after completing Level 1. | Continue initially failed to load Level 2 in build #134. | Level02 was missing from the committed build configuration. | Updated EditorBuildSettings.asset, pushed the changes to GitHub and successfully retested using build #135. | Pass after fix |
| iPhone 17 / iOS 26.6.2 | Game Over | Game Over panel appears when the underground timer reaches zero. | Game Over panel appeared correctly. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Restart level | Current level restarts and the countdown resets to 10 seconds. | Level restarted and the timer reset correctly. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Vibration feedback | Device provides vibration feedback when switching between worlds. | A short vibration occurred when flipping in either direction. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Disable vibration | Vibration feedback stops when disabled in Settings. | No vibration occurred when switching between worlds. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Application backgrounding | Gameplay automatically pauses when the application enters the background. | The pause menu appeared when returning to the application. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Resume gameplay | Player resumes gameplay from their previous position. | Gameplay resumed from where it was interrupted. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Saved level progression | Returning to the main menu and selecting Play loads the unlocked level. | The initial build returned the player to Level 1 instead of Level 2. | Level progression was unsuccessful in build #134. | Retested following the build configuration fix. Level 2 loaded successfully in build #135. | Pass after fix |
| iPhone 17 / iOS 26.6.2 | Persistent save data | Unlocked level progression remains saved after completely closing and reopening the application. | Level 2 remained unlocked after the application was relaunched. | None. | Fully closed the application using the iOS app switcher and relaunched it on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Reset progress | Reset Progress clears unlocked level progression and returns the player to Level 1. | Selecting Play after resetting progress loaded Level 1. | None. | Tested on 9 December. | Pass |
| iPhone 17 / iOS 26.6.2 | Main menu initial state | Main menu opens without the Settings panel being displayed automatically. | The Settings panel was initially visible when launching the game. | Settings panel was enabled by default. | Disabled the panel in the MainMenu scene and included the change in the updated build. | Pass after fix |
| iPhone 17 / iOS 26.6.2 | Landscape Settings layout | All Settings elements remain visible within the screen boundaries. | The Settings heading was partially cut off in build #134. | Canvas scaling did not accommodate the wider mobile aspect ratio. | Created a custom iPhone 17 resolution in Unity, adjusted Canvas Scaler Match from 0.5 to 1 and increased the Settings panel width to 2600 in both gameplay scenes. Successfully retested in build #135. | Pass after fix |
| iPhone 17 / iOS 26.6.2 | Timer visibility during pause | Timer is hidden when gameplay is paused and reappears when gameplay resumes. | Timer initially remained visible over the pause interface. | Timer visibility was not linked to gameplay interruptions. | Updated UndergroundTimer.cs and successfully retested using build #136. | Pass after fix |
| iPhone 17 / iOS 26.6.2 | Timer visibility during rotation warning | Timer is hidden when the rotation warning is displayed. | Timer initially remained visible alongside the rotation warning. | Timer UI remained active during orientation changes. | Updated the timer visibility logic and successfully retested using build #136. | Pass after fix |
| iPhone 17 / iOS 26.6.2 | Pause menu orientation | The pause interface remains appropriate when the device orientation changes. | The pause menu did not display correctly when the device was rotated into portrait. | Incomplete orientation handling during pause. | Recorded as an outstanding fault for further development before the final submission. | Fail - Open |

## iOS Build History

Multiple iOS builds were generated using the university build server throughout development. Earlier builds established physical device compatibility, while subsequent builds were used to investigate faults and evaluate newly implemented functionality.

| Date | Build Number(s) | Build Status |
| --- | --- | --- |
| 14 November 2026 | #75, #76 | Failed |
| 14 November 2026 | #77, #78 | Expired |
| 16 November 2026 | #79 | Expired |
| 16 November 2026 | #80, #81, #82, #83, #84 | Successful |
| 17 November 2026 | #89, #90 | Successful |
| 9 December 2026 | #134 | Successful |
| 9 December 2026 | #135 | Successful |
| 9 December 2026 | #136 | Successful |

A successful build indicates that the build generation process completed successfully. It does not independently confirm that every gameplay feature passed physical device testing.

## Development Build Iterations

| Date | Build(s) | Development and Testing Outcome |
| --- | --- | --- |
| 14 November 2026 | #75 - #78 | Initial iOS build generation and device installation. Build #75 encountered a Unity Editor licensing issue. A device registration error was also encountered during the initial setup. The application was subsequently installed and launched after enabling Developer Mode. Initial touch controls worked but were difficult to press due to their small size. |
| 16 November 2026 | #79 - #84 | Tested the updated forest environment and player functionality. Physical device testing revealed player visibility, spawning and ground collision faults that were not present in Unity Play Mode. The ground configuration and player positioning were corrected. The rotation warning layout was also improved and successfully retested. |
| 17 November 2026 | #89, #90 | Further iOS builds were generated during development of the interactive tutorial, replay tutorial option, pause menu and Settings interface. Individual physical test outcomes for these builds were not separately recorded. |
| 9 December 2026 | #134 | Initial Milestone 3 testing of the updated gameplay and mobile features. Identified faults with Level 2 progression, saved progression, Settings panel clipping and the initial main menu state. Vibration feedback worked successfully. |
| 9 December 2026 | #135 | Retested the corrected build configuration and landscape UI adjustments. Level progression, persistent save data, application pause and resume behaviour and the Settings interface worked successfully. Timer visibility and portrait pause menu issues were identified. |
| 9 December 2026 | #136 | Retested the updated underground timer visibility logic. The timer was successfully hidden during gameplay interruptions. This was the latest tested build prepared for Milestone 3. The portrait pause menu issue remained outstanding. |

The November builds have been grouped by date because the exact relationship between every individual build number and corrective change was not separately recorded.

## Build History Evidence

<img width="603" height="1311" alt="IMG_2335" src="https://github.com/user-attachments/assets/5aeb26ea-bfe8-4b30-bbac-b4c6ad534202" />

*Figure 1: University iOS build server history showing builds generated between 14 November and 9 December 2026.*

## Testing Evaluation

Physical device testing was an important part of the development process because several faults were not apparent when testing exclusively within the Unity Editor.

During the November testing period, the player worked correctly in Unity but encountered visibility and collision issues on the iPhone. Investigating the ground configuration highlighted the importance of testing physics behaviour on the intended platform rather than assuming that successful Editor testing would produce identical results on a mobile device.

The December testing period revealed a similar difference with level progression. Level 2 was accessible within Unity but initially failed to load on the iPhone because the updated build scene configuration had not been committed to GitHub. Correcting this issue demonstrated the importance of ensuring that all required project configuration files were included in version control.

The Settings interface also appeared correctly within Unity's standard landscape preview but was partially clipped on the physical device. Creating a custom Game view resolution matching the iPhone 17 allowed the interface to be evaluated more accurately before generating another build.

The latest tested build demonstrated a functional core gameplay loop with successful level completion, failure and restart functionality. Vibration feedback and persistent level progression were also confirmed through physical device testing. Application backgrounding and resuming worked without losing the player's current position.

One outstanding issue remained with the pause menu when switching into portrait orientation. This was recorded for further development before the final submission.

## Testing Limitations

Physical device testing was limited to one iPhone 17. Compatibility across additional mobile devices, operating system versions and screen sizes has not yet been established.

Safe-area handling and vibration behaviour on unsupported devices require further dedicated testing.

The operating system version used during the November testing period was not separately recorded. The iOS version documented for December testing was 26.6.2.

Further physical device testing will be carried out before the final submission to evaluate outstanding faults and wider mobile compatibility.
