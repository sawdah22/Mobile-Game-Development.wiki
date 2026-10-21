# Introduction

This page documents the design and development of the characters for Above & Below. I chose to create three different character designs: Mushroom Buddy, Hooded Adventurer and Forest Sprite. I wanted the characters to have a cute, distinctive pixel-art style that would appeal to a range of players and suit the game’s Surface and Underground environments.

I used Pixilart to create the character sprites on individual 64 × 64 pixel canvases. This resolution allowed me to include recognisable details while maintaining the pixel-art appearance. The development process involved designing the characters, creating animation frames, exporting sprite sheets and beginning their implementation in Unity.


## Mushroom Buddy

### 1.1 Character Concept and Design

Mushroom Buddy was the first character I decided to develop. I wanted a character that was simple, recognisable and visually suited to the nature-inspired environments of Above & Below.

The design features a large red mushroom cap with white spots, a small face, a light-coloured body and green details. The oversized mushroom cap helps establish a distinctive silhouette, making the character recognisable even at a small size.

I chose Mushroom Buddy as the first character to implement in Unity because developing one character completely would allow me to test the movement and animation systems before applying them to the other designs.

### 1.2 Creating the Pixel Art

I created Mushroom Buddy using Pixilart on a 64 × 64 canvas. I began by drawing the character’s outline, focusing on the mushroom cap, body, arms and legs. I then added the facial features and smaller details.

Once the outline was complete, I introduced the colour palette, including the red mushroom cap, white spots, pink shading and green accents.

<img width="300" height="300" alt="IMG_0010" src="https://github.com/user-attachments/assets/2d4960ea-c756-4d48-a92d-b704bd9b8dd2" />

Figure 1: Early development of Mushroom Buddy’s silhouette 

<img width="300" height="300" alt="IMG_0011" src="https://github.com/user-attachments/assets/b8538d7d-a520-423b-a12c-e57cfe1d3b07" />

Figure 2: Adding colours and details to the character.

<img width="300" height="300" alt="IMG_0012" src="https://github.com/user-attachments/assets/1b8e2551-5c0e-4d20-bbe6-559cb5198227" />

Figure 3: Completed Mushroom Buddy character design.

Working at 64 × 64 pixels meant that individual pixel placement was important. I needed to ensure the character remained clear and recognisable without adding unnecessary detail.

### 1.3 Creating the Walking Animation

After completing the character’s appearance, I began creating a walking animation. I chose a four-frame walking cycle to keep the animation manageable while still creating visible movement.

The animation follows this sequence:

Neutral standing position.
One leg stepping forward.
Return to the neutral position.
Opposite leg stepping forward.
I created the frames by making small changes to the character’s legs and body position while keeping the overall design consistent.

<img width="500" height="100" alt="IMG_0016" src="https://github.com/user-attachments/assets/4a58e728-6fee-424a-b4fb-7b0fb52443c2" />

Figure 4: Four-frame walking animation created for Mushroom Buddy.

Using fewer frames made the animation easier to manage while still producing a suitable walking effect for the game.

### 1.4 Jumping Animation

I also created separate sprites for Mushroom Buddy’s jumping movement. These are intended to visually distinguish jumping and falling from the normal walking and idle animations.

Current progress: The jumping sprites have been created, but the jumping and falling animations have not yet been fully implemented in Unity.

<img width="400" height="100" alt="IMG_0018" src="https://github.com/user-attachments/assets/d9fee464-d96b-45a2-87cb-94d9eb74bfe6" />

Figure 5: Jumping sprite designed for Mushroom Buddy.

### 1.5 Importing Mushroom Buddy into Unity

After creating the character artwork, I exported the sprites and imported them into my Unity project. I configured the sprite sheet so that the individual animation frames could be separated and used within Unity’s animation system.

I then created two animations:

MushroomBuddy_Idle.anim
MushroomBuddy_Walk.anim

I used Unity’s Animator Controller to manage the transition between the idle and walking states.The idle animation is the default state, while a Boolean parameter named isWalking determines whether the character should switch to the walking animation.This allows the character to remain idle when stationary and automatically play the walking animation when moving.

<img width="556" height="597" alt="Screenshot 2026-10-21 160734" src="https://github.com/user-attachments/assets/4c828827-1630-44eb-9205-b5a828648f8e" />
Figure 6: Configuring the character sprite sheet in Unity.

<img width="1100" height="549" alt="Screenshot 2026-10-21 160836" src="https://github.com/user-attachments/assets/bb008d49-c927-423e-bf14-7125065ad4ee" />

Figure 7: Animator Controller showing the idle, walking and jumping states and their transitions.

### 1.6 Implementing Character Movement

To control Mushroom Buddy, I created a C# script named MushroomBuddyMovement.cs. The script uses Unity’s Rigidbody2D component to control horizontal movement and jumping. Horizontal input is read using Input.GetAxis("Horizontal"), allowing the character to move left and right using the keyboard. The horizontal movement is applied through Rigidbody2D.linearVelocity, while the vertical velocity is preserved so that gravity and jumping continue to function correctly.I also used SpriteRenderer.flipX to change the direction the character faces. This allows the same sprites to be used for movement in both directions without needing to create a separate set of mirrored animations.The isWalking Animator parameter is updated according to whether the player is moving.

<img width="500" height="406" alt="Screenshot 2026-10-21 161408" src="https://github.com/user-attachments/assets/5f05ac89-5345-438c-b7ce-5a2c20ee2518" />
<img width="500" height="377" alt="Screenshot 2026-10-21 161417" src="https://github.com/user-attachments/assets/b29dcbd0-f5ce-4d3e-b41d-3e6baee5609b" />
Figure 8: Testing horizontal movement and sprite flipping in Unity. Mushroom Buddy changes direction depending on the players movement input. 

### 1.7 Implementing Jumping and Ground Detection

Once horizontal movement was working, I added a jumping mechanic using the Space key.I initially tested a jump force of 7, but this caused the character to jump higher than intended. I reduced the value to 4 to produce a more suitable jump height for the prototype. During testing, I discovered that the character could repeatedly jump while already in the air.To prevent this, I implemented a ground detection system using Physics2D.OverlapCircle. I created a child GameObject named GroundCheck and positioned it near the character’s feet. I also created a dedicated Ground layer and assigned it to the platform. The jumping condition checks whether the GroundCheck area overlaps an object on this layer before allowing another jump. This prevents the character from jumping again until it has landed.

### 1.8 Problems Encountered and Solutions

Problem 1 — Unity input handling

When implementing movement, I encountered an issue caused by Unity’s input handling configuration.

Solution: I changed the project’s Active Input Handling setting to Both, allowing the existing Input Manager functions to work alongside the newer Input System.

Problem 2 — Repeated jumping in mid-air

Initially, Mushroom Buddy could jump repeatedly without touching the ground.

Solution: I implemented a ground detection check and modified the jumping condition so the character could only jump when grounded.

Problem 3 — Jumping stopped working after adding ground detection

After introducing the ground detection system, Mushroom Buddy could no longer jump.

I initially adjusted the GroundCheck position and detection radius to investigate the problem. After checking the Inspector settings, I discovered that the Ground Layer field was set to Nothing instead of Ground.

Solution: I selected the correct Ground layer in the movement script’s Inspector settings. This allowed the ground detection system to recognise the platform correctly.

This issue demonstrated the importance of checking Unity’s Inspector configuration as well as the C# script when debugging gameplay mechanics.

### 1.9 Testing and Current Progress

I tested Mushroom Buddy in Unity’s Play mode to check that:

The character moves left and right.
The walking animation plays during movement.
The idle animation plays when stationary.
The character faces the correct direction.
Pressing Space makes the character jump.
The character lands on the platform.
The player cannot repeatedly jump while airborne.
The character can jump again after landing.
These tests were successful.

Current status: Horizontal movement, idle and walking animations, jumping and ground detection are working. The next task is to implement the jumping and falling animations.

## Hooded Adventurer

### 2.1 Character Concept and Design

Hooded Adventurer was created as an alternative playable character with a more traditional adventure-game appearance. I wanted this character to contrast with Mushroom Buddy while still fitting the same pixel-art style.The design includes a large cream-coloured hood, orange hair, a red scarf, a backpack and brown-orange clothing details. These features help communicate the character’s adventurous appearance and distinguish it from the other character designs.

### 2.2 Creating the Pixel Art

I created Hooded Adventurer using Pixilart on a 64 × 64 canvas. I began by outlining the hood, head, body and limbs. I then added the backpack and clothing details before introducing the final colours and shading.

<img width="300" height="300" alt="IMG_0020" src="https://github.com/user-attachments/assets/22077d62-f1d9-4700-baa4-1f89a86b00a0" />

Figure 9: Initial outline of Hooded Adventurer.

<img width="200" height="200" alt="IMG_0021" src="https://github.com/user-attachments/assets/6f910fcf-5a15-42b6-bfd2-d36a95a88af4" />

Figure 10: Completed Hooded Adventurer design.

I paid particular attention to the contrast between the cream hood, purple interior, orange hair and red scarf so that the different elements remained visible at a small resolution.

### 2.3 Creating the Walking Animation

After completing the base design, I created a four-frame walking animation. The frames show changes in the character’s leg and arm positions to create the appearance of walking. I kept the character’s main proportions and colours consistent across the frames to avoid unwanted visual changes during playback.

<img width="500" height="100" alt="IMG_0023" src="https://github.com/user-attachments/assets/3bf34ae2-7882-4f62-9f4c-28d567bcfdd0" />
Figure 11: Hooded Adventurer’s four-frame walking animation.

I also created separate sprites for Hooded Adventuer jumping movement. These are intended to visually distinguish jumping and falling from the normal walking and idle animations.

<img width="500" height="100" alt="IMG_0025" src="https://github.com/user-attachments/assets/963d1c29-d97d-4d00-bad2-3e2f91e39cbd" />
Figure 12: Jumping sprite designed for Hooded Adventuer

### 2.4 Unity Implementation and Testing

Hooded Adventurer’s character artwork, walking and jumping animation frames have been created.The character has not yet been fully implemented or tested in Unity.

Future work will involve importing the sprites, configuring the Animator Controller and connecting the character to the movement system.

## 3. Forest Sprite

### 3.1 Character Concept and Design

Forest Sprite was selected as the third character design.I wanted a nature-inspired character that would complement the game’s Surface environment and offer a different appearance from Mushroom Buddy and Hooded Adventurer.The design features a light-coloured body, small antler-like branches, green leaves and a leafy scarf or cape.The green and brown details help establish a connection to the forest environment.

### 3.2 Creating the Pixel Art

I created Forest Sprite using a 64 × 64 pixel canvas in Pixilart.I began by outlining the head, ears, branches, body and legs.Once the outline was complete, I added the facial features and developed the colour palette using cream, brown and green tones.

<img width="300" height="300" alt="IMG_0027" src="https://github.com/user-attachments/assets/c3251417-d244-4cb2-b7ff-0a78337856cc" />

Figure 13: Initial Forest Sprite design.

<img width="300" height="300" alt="IMG_0029" src="https://github.com/user-attachments/assets/4c67d3a7-23bc-41e9-91f2-199be5f1337b" />

Figure 14: Completed Forest Sprite character.

The main challenge was keeping the smaller features, such as the leaves and branches, recognisable within the limited pixel resolution.

### 3.3 Animation Frames

I also experimented with additional Forest Sprite poses to explore how the character could move.

<img width="400" height="100" alt="IMG_0030" src="https://github.com/user-attachments/assets/2bc499f5-c83f-48af-8d80-2f671659cdff" />
Figure 15: Forest Sprite walking animation frames.

<img width="400" height="100" alt="IMG_0032" src="https://github.com/user-attachments/assets/0415136e-e3d0-43b8-bb8e-15d9253b5c57" />
Figure 16: Jumping animation Forest Sprite poses.

### 3.4 Unity Implementation and Testing

Forest Sprite’s artwork and initial animation frames have been created.The character has not yet been fully implemented or tested in Unity.Future development will involve preparing the sprite sheets, importing the artwork and configuring the required animations.



## 4. Evaluation and Reflection

Creating the three characters helped me develop my understanding of pixel-art design and frame-based animation.Using a consistent 64 × 64 resolution provided a shared technical format for the characters while allowing each design to have its own appearance.I learned that small adjustments to individual pixels can significantly affect a character’s appearance and animation. I also found that a simple four-frame walking cycle could create a recognisable walking motion without requiring a large number of sprites.Implementing Mushroom Buddy in Unity helped me understand how artwork, Animator Controllers, C# scripts and physics components work together.The problems encountered during jumping and ground detection also improved my understanding of debugging. In particular, I learned that gameplay problems can be caused by incorrect Inspector settings rather than errors in the script itself.

Moving forward, I plan to complete Mushroom Buddy’s jumping and falling animations before continuing with the other characters and the game’s core Above & Below mechanic.

This page will be updated as further character development, implementation and testing are completed.







