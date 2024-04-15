## Week 1

**Find a p5js sketch that tickles your fancy**

[ims01 - chlo.](https://editor.p5js.org/kg3171/sketches/9E7SkIi1J)

**Description/Comments:**

The program preloads a variety of sound files representing different instruments, such as cellos, clarinet, oboe, drum, and abstract sounds, ensuring they are ready for instant playback to avoid delays. In the setup() function, the application initializes a canvas and sets up random positions and colors for visual elements that correspond to these sounds. This randomness introduces visual variety each time the program is run.

Once the application is running, the draw() function continuously updates the visuals on the canvas. It checks whether the user has decided to hide or show instructions with a mouse click and maps the playback times of each sound file to visual transformations. For example, the playback of cello sounds is visualized as vertical rectangles that grow in height, while clarinet sounds cause rectangles to expand and contract dynamically around the center of the canvas.

User interactions are handled in the keyPressed() function, where pressing specific keys triggers the playback of associated sounds and updates the visual elements linked to those sounds. For example, pressing 'a' plays the clarinet sound, and the visuals react accordingly. The mousePressed() function allows users to toggle on-screen instructions, enhancing interactivity by letting users control what information is displayed. Overall, this sketch blends sound and visual elements in real-time, responding to user inputs to create a dynamic and engaging multimedia experience. This approach is often utilized in digital arts to create installations that invite audience participation, making each interaction unique.

----------------------------------------------------
## Week 2

Prepare a p5js sketch to display on a big screen

[ims02-chlo.](https://editor.p5js.org/kg3171/sketches/IO23zlwZ3)

Description/Comments:

The code is a p5.js sketch that dynamically generates a visual representation titled "息するコード" (Breathing Code) by Shunsuke Takawo. The code uses a recursive function to create a fractal-like pattern of rectangles, which change size and position based on a combination of sine and cosine functions, creating a pulsating, breathing effect. Each rectangle is filled with characters from the title, adding a textual layer to the visual complexity. The sketch employs a variety of color schemes, and the appearance of the rectangles and text changes over time, creating a continuous, animated effect.

Visuals: pulsating, breathing effect through the recursive subdivision of rectangles, with their sizes modulated by sine and cosine functions, reflecting the "Breathing Code" concept.

Geometry: creating movement of the rectangles

Interactive Resizing: The sketch responds to window resizing events, adapting the canvas size and recalculating dimensions to maintain the visual integrity of the artwork.

Color Schemes: The code uses predefined color palettes to fill the shapes, contributing to the aesthetic diversity and visual appeal of the generated pattern.

----------------------------------------------------
## Week 3

**Data**

[ims03-chlo.](https://editor.p5js.org/kg3171/sketches/01Twqt8Ct)

Description/Comments:

This code creates a dynamic, interactive visual art piece in p5.js, where 200 circular shapes ("clips") are animated against a black background, continuously moving randomly while smoothly transitioning through a predefined array of colors. The colors change more rapidly every few seconds, creating a visually engaging effect. The clips exhibit a pulsing behavior by gradually increasing and then resetting their transparency, adding depth to the visualization.

fullscreen: added a full-screen button at the bottom that enables the sketch to enter full screen when pressed

data: focuses in on the seconds and changes the color every second & grabs random color in the color array to change the sketch's color

canvas: canvas is set to windowWidth and window height which allows it to fit in any size window