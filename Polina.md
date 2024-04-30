### Week 01 -- [ims01-paulineium](https://editor.p5js.org/pk2196/sketches/CHGZXqDjz)

### Week 02 -- [ims02-paulineium](https://editor.p5js.org/pk2196/sketches/IweQ98r2b)

Notes on my experience: Since the sketch that I found from week 01 had a user interaction element, I made a new one myself that didn't have any interaction and could easily be displayed on a screen. The sketch draws five shapes that move around the canvas, bouncing off its edges and changing colors upon each collision. I'm using windowWidth and windowHeight to set up the drawing canvas to fill the entire browser window, as well as fullscreen() which attempts to enter fullscreen mode, making the canvas cover the whole screen. However I am getting an error on the line where I use the function: 🌸 p5.js says: [sketch.js, line 3] An error with message "Permissions check failed" occurred inside the p5js library when fullscreen was called. If not stated otherwise, it might be an issue with the arguments passed to fullscreen. (http://p5js.org/reference/#/p5/fullscreen)

### Week 03 -- [ims03-paulineium](https://editor.p5js.org/pk2196/sketches/mfF-qYkEJ)
For this assignment, I created my own sketch – it uses an array of particles that respond to mouse interactions. I also added the button to go full screen and out of it. (I also updated my sketch from week 02 to make the full screen function work correctly).

### **Week 04 -- Final Project Proposal** 🧚‍♀️

"Interactive Particle System Designer." Allowing users to create and manipulate dynamic particle systems in real-time, offering an immersive visual experience on a large scale. 

Users will be able to adjust parameters such as particle size, color, velocity, and behavior (like attraction and repulsion forces) in real-time. The main attraction is the visual display of particles that react to user input and possibly even environmental factors like sound or movement, captured through sensors or live input.

I will likely use p5.sound for this to integrate sound that influences particle motion or reacts to music, and HTML / CSS to design a responsive UI

Resources:

- The Nature of Code by Daniel Shiffman: Especially the chapters on particle systems and physics simulations. [Nature of Code](http://natureofcode.com/)
- p5.js Examples that involve particle systems and interactivity. (Inspo)
- https://openprocessing.org/sketch/2160959
- https://openprocessing.org/sketch/1990191
- https://openprocessing.org/sketch/835887

### Week 05 -- Final Project Progress

[ims05-paulineium](https://editor.p5js.org/pk2196/sketches/JU7KZlsY1)

This week I've been working on my p5 sketch: I've adjusted my original idea a little bit and decided to work with particles based on an image. I found that the technique works best with black-and-white images so that is what I chose to work with. I have a few other options available to see what fits best. Currently, the image is also vertical and the sketch doesn't have the fullscreen option, because it would still be fixed to the image size, so I am trying to work around that. 
I made the sketch rasterize the image and currently, it reacts to a user's mouse movement for tiles changing the size. I am keeping the fact that it's meant to be displayed on a big screen in mind, so I might replace this interaction with hand movement instead. The next thing on my agenda is to research the ml library to see if it could work with hand gestures instead.

### Week 06 -- Final Project 🌊

https://editor.p5js.org/pk2196/sketches/9EiCMF9cV

I deviated from my original idea quite a bit but kept the concept of working with images and their rasterization. It's a visually appealing process to me and it helped that I worked with something similar previously using open processing. The sketch essentially creates an animated graphics display where two images are combined in a tiling process, with each tile's content and size determined by sine wave functions. I'm also using p5.Graphics to draw into an off-screen graphics buffer (ref. https://p5js.org/reference/#/p5/createGraphics). I also uploaded an external typeface to put on top of the animation.
My recent trip to Japan inspired the project, and I'm using two images, one of which is a famous painting "The Great Wall off Kanagawa'. During my final project check-in, I had a different image that used a mouse interaction for the scaling of the tiles. We talked a bit about how I could use several images and store them in an array to move between for a rasterized animation. I was trying that out at first but then found I was not too fond of the way they were not blending in seamlessly, so I did some research and ended up storing them separately in buffers. The final animation puts 4 graphic objects together and applies a blue tint for a matched aesthetic. 
Thank you for a great semester!