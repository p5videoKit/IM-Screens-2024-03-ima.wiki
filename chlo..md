## Week 1

**Find a p5js sketch that tickles your fancy**

[ims01 - chlo.](https://editor.p5js.org/kg3171/sketches/9E7SkIi1J)

**Description/Comments:**

The program preloads a variety of sound files representing different instruments, such as cellos, clarinet, oboe, drum, and abstract sounds, ensuring they are ready for instant playback to avoid delays. In the setup() function, the application initializes a canvas and sets up random positions and colors for visual elements that correspond to these sounds. This randomness introduces visual variety each time the program is run.

Once the application is running, the draw() function continuously updates the visuals on the canvas. It checks whether the user has decided to hide or show instructions with a mouse click and maps the playback times of each sound file to visual transformations. For example, the playback of cello sounds is visualized as vertical rectangles that grow in height, while clarinet sounds cause rectangles to expand and contract dynamically around the center of the canvas.

User interactions are handled in the keyPressed() function, where pressing specific keys triggers the playback of associated sounds and updates the visual elements linked to those sounds. For example, pressing 'a' plays the clarinet sound, and the visuals react accordingly. The mousePressed() function allows users to toggle on-screen instructions, enhancing interactivity by letting users control what information is displayed. Overall, this sketch blends sound and visual elements in real-time, responding to user inputs to create a dynamic and engaging multimedia experience. This approach is often utilized in digital arts to create installations that invite audience participation, making each interaction unique.