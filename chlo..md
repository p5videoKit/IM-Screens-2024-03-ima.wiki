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

----------------------------------------------------
## Week 4

**Final Proposal**

Concept: 

For my final project, I’m thinking of creating an interactive photo booth project that leverages p5.js to transform traditional photo booth experiences with digital enhancements and touchless interactions. I would hope to explore the concept revolving around gesture recognition technology, allowing users to control photo captures and filter selections through simple hand gestures—such as a wave to snap a photo or specific motions to switch filters. The booth would feature dynamic filters linked to these gestures; for example, a thumbs-up might activate a bright, joyful filter, while user movements could animate the background, creating visually engaging effects that integrate into the photos. Designed to accommodate multiple users, the booth would enable collaborative interactions, allowing individuals to jointly control settings and choose filters. To assist users, the system would provide visual and auditory feedback to indicate recognized gestures and confirm actions taken. Users could personalize their experience by selecting themes that adjust the available filters and backgrounds, making each session unique. The proposed booth would also include easy social sharing options and be accessible to all users, with high-contrast visuals for the visually impaired and simplified gesture options for those with limited mobility. Real-time photo editing capabilities would allow for on-the-fly adjustments before finalizing images. To increase engagement, the booth would incorporate gamification elements, rewarding users for using various features with points redeemable for digital content or physical prints. This project aims to blend technology, creativity, and interactive design, offering a unique, fun, and innovative way for users to capture and share memories, all through the capabilities of p5.js.

Plans:

I would say that my plans for this project would be to first develop a basic photo booth like the ones that you would find in the world. After I have the basic code for my sketch, I will work on adding more details and functionalities. Finally, I hope to experiment with different interactive forms using webcams potentially. 

**Optional: Build on the p5moExamples**

Updated Link: [ims04-chlo.](https://editor.p5js.org/kg3171/sketches/4sp9J0yL-f)

I decided to choose the photo booth 70 examples to work off of. In the code, I first added a button where the user could experience big and small screens as they press the full-screen button. Additionally, the code originally only had the image saved to the canvas. As an improvement, I also created a button so that once it is pressed, the image would directly save onto the computer. This allows users to not have to take screenshots every time they want to take a picture of the screen.

**Brief Summary of 4 weeks:**
Throughout the weeks so far in IMS, I was able to dive deeper into the use of p5, whether that includes the video kit or the p5moLibrary. These few weeks allowed me to understand not just the surface of p5 where we write the code, but all the other possibilities that contribute to it. Additionally, not just p5js itself, we are also taught how to send our work on bigger screens. I had always been curious about the process behind this and was glad to get the opportunity to finally experience it myself. After learning all these new skills, I now have a wider range of possibilities for my projects in the future as I can utilize them. 

----------------------------------------------------
## Week 5

**status of the final project**

[ims05-chlo.](https://editor.p5js.org/kg3171/sketches/wRGzcNFRu)

Progress: 

This week I worked on implementing the overall function of the photo booth allowing it to take a total of 4 pictures one at a time and in the end it'll turn into a photo strip the user can save. How my photo booth works so far is that the user can choose the countdown time for when the camera takes each shot as I've realized in the traditional photo booths out in the world right now, there isn't an opportunity for users to decide the time they need. I've only incorporated a few camera filters so far and I might include more in the future, but the user can choose between those as well as the color for the border of the photo strip. Finally, the user can also customize the photo strip by incorporating text (e.g. date the picture was taken). Once the photo is taken the user can save the picture by pressing the save button. There is also audio added to make it not awkward during wait time. 

Problems/Plans:

I haven't explored this feature much, but I'm still not sure about the incorporation of hands-off interactivity and how I'll be able to add that to my photo booth as of now. Thus, my plan for this week would be use explore the interactivity I'm thinking of incorporating as well as work further on the UI of the page as well as the photo strip decoration. Overall I'm looking to experiment more and see how new features could be added. 

Questions:

I think the question I have is how my photo booth can be implemented further. Another question would be how can I let the users see the countdown in text, so they can know beforehand when the picture is going to be taken. 

----------------------------------------------------
## Week 6

**Final project**

[PhotoBooth - IMS](https://editor.p5js.org/kg3171/sketches/7bTAzOws8)

[Final Slides](https://docs.google.com/presentation/d/1NJ9jW1yeroKl5-Artgpyv0JIPfQSKauvNYvHuwlFAb0/edit?usp=sharing)

For my final project, I ended up creating a photo booth like the ones you get to see outside in the real world. Though the overall structure is the same, I added some functionality that enhances its usability of to be more easily used. The photo booth I created provides the users with more choices they can make and control. Through user testing, I got the feedback that timing was an issue in typical photo booths. Thus, in order to improve on this, I added a drop-down menu that allows the users to choose however much time would like. Other customization like self-inputted text, as well as the color of the border, and filter style could be chosen by the user. 

Last week, what I changed was the emojis that I had structured in a line in the middle, but now they are randomly selected from an array and spread throughout the photo strip. An improvement I made is the incorporation of the start-over button that allows users to try over again without having to reload the page. I would say the main goal of my final project is to portray a sense of connectedness through the sharing of the photo booth. In order to achieve this, I went for a fun theme that would allow users to be more drawn. 

Next steps?: I would say my goal for the next step is to incorporate images that users are able to drag into the photo strip as decoration. Along with that, right now the photo strip just directly saves to the computer but in the future, I hope to include a function where users can type their email or phone number and the pictures will get sent to them. 