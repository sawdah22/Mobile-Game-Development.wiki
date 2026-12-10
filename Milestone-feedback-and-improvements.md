## Milestone 1 - Project Foundation

**Result: 5/5 checklist items achieved (100%)**

Milestone 1 focused on establishing the project foundation and demonstrating an appropriate development plan for Above & Below.

### Feedback Received

> Excellent work – every checklist item was achieved. Keep this momentum going into Milestone 2.

### Response to Feedback

| Assessment Criteria | Mark | Feedback Received | Subsequent Development and Improvements |
| --- | --- | --- | --- |
| GitHub repository | 1/1 | Repository was configured correctly, the module team had access, the Unity project was successfully pushed and an appropriate Unity .gitignore was in use. | Continued using GitHub throughout development. Separate branches and pull requests were used to manage new features and corrective changes. |
| Design proposal | 1/1 | The proposal clearly identified the game concept, intended audience, target platform, core gameplay loop and screen orientation. | Developed the original concept into a playable platformer featuring surface and underground environments, an interactive tutorial and level progression. |
| Wireframes, touch controls and mobile feature | 1/1 | The proposal included interface wireframes, a proposed touch-control scheme and a selected mobile-specific feature. | Implemented on-screen movement, jump and flip controls. Interface layouts were refined through physical device testing, and vibration feedback was integrated into the world-switching mechanic. |
| Development plan | 1/1 | GitHub Issues or a Project board contained at least five meaningful and appropriately prioritised tasks. | Continued using GitHub Issues and the project board to organise development tasks and track progress. |
| Commits and technical experiment | 1/1 | At least six meaningful commits were recorded across three separate development dates, with evidence of an initial technical experiment or mobile-device build. | Maintained regular commits throughout development and generated multiple iOS builds to evaluate functionality on the intended platform. |

### Reflection

All Milestone 1 assessment criteria were achieved, and no specific corrective actions were requested.

Following the positive feedback, I continued developing the original game concept while maintaining the established version control and project management practices. The initial proposal provided a foundation for implementing the gameplay mechanics and evaluating their suitability for mobile devices.

### Feedback Evidence

<img width="603" height="1311" alt="IMG_2336" src="https://github.com/user-attachments/assets/a1e2563d-65c2-4390-af07-90c6ad4351c0" />

*Figure 1: Written Milestone 1 feedback received through Moodle, confirming that all five checklist items were achieved.*

## Milestone 2 - Vertical Slice

**Result: 5/5 checklist items achieved (verbally confirmed by the module lecturer).**

### Feedback Received

At the time of preparing Milestone 3 on 10 December 2026, written feedback for Milestone 2 had not yet been made available through Moodle.

The module lecturer verbally confirmed that all five checklist items had been achieved. Therefore, the following improvements reflect the development completed since Milestone 2 rather than responses to specific written feedback.

### Subsequent Development and Improvements

| Development Area | Improvements Made Since Milestone 2 |
| --- | --- |
| Level design | Refined the surface and underground environments and developed a second playable level. |
| Interactive tutorial | Implemented contextual tutorial instructions introducing movement, jumping and the world-switching mechanic. Added an option to replay the tutorial from the main menu. |
| Gameplay progression | Implemented level completion and progression from Level 1 to Level 2. |
| Underground timer | Introduced a countdown mechanic that decreases while the player is underground and retains the remaining time when returning above ground. |
| Failure and restart | Implemented a Game Over interface when the underground timer expires, allowing the player to restart the level. |
| Mobile-specific functionality | Integrated vibration feedback when switching between worlds, with an option to enable or disable vibration through Settings. |
| Data persistence | Implemented persistent level progression using PlayerPrefs, alongside a Reset Progress option. |
| Application lifecycle | Implemented automatic pausing when the application enters the background or loses focus. |
| User interface | Refined interface scaling and corrected layout issues identified through physical device testing. |
| Version control | Continued using meaningful commits, feature branches and pull requests to manage development. |
| Physical device testing | Generated additional iOS builds, investigated faults and successfully retested corrective changes on an iPhone 17. |

### Reflection

Following Milestone 2, development focused on progressing the vertical slice towards a functional release candidate. The core gameplay was expanded to include level progression and failure conditions, while additional mobile functionality improved the overall experience.

Physical device testing helped identify issues that were not apparent within the Unity Editor. These findings informed corrective changes to the gameplay configuration and user interface.

Written Milestone 2 feedback will be reviewed and incorporated into the final portfolio once it becomes available.

---

## Prioritised Known Faults

The following outstanding issues and testing limitations were identified during preparation for Milestone 3.

| ID | Known Fault or Limitation | Priority | Planned Action | Status |
| --- | --- | --- | --- | --- |
| KF01 | The pause menu does not display correctly when the device is rotated into portrait orientation during gameplay. | High | Restrict gameplay pause interfaces to landscape orientation and ensure the rotation warning takes priority when the device is held in portrait. | Open |
| KF02 | Safe-area compatibility has not been independently verified across different screen sizes. | Medium | Review UI positioning against device safe areas and test additional screen resolutions. | Further testing required |
| KF03 | Physical device compatibility has only been confirmed on one iPhone 17. | Medium | Conduct additional testing on other supported mobile devices where available. | Further testing required |
| KF04 | Vibration behaviour on devices without vibration support has not been physically verified. | Low | Verify that gameplay continues normally when vibration is unavailable. | Further testing required |

### Development Priorities

The remaining orientation issue will be addressed before the final submission. Further compatibility testing will also be carried out where suitable devices are available.

The latest tested release candidate is iOS build #136. Previously identified faults and their corrective actions are documented separately on the Physical Device Testing - Milestone 3 Wiki page.