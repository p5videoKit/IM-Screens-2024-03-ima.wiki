# Week 1
**Find a p5js sketch that tickles your fancy**

[ims-01-Jiaz](https://editor.p5js.org/jiaying0822/sketches/jYTEhmWCm)

**Description/Comments:**

I found this sketch on OpenProcessing and it is a sketch that generates random faces with different colored shapes on different backgrounds every time the sketch is played. Some of the interactions that the user can have with this sketch are mouse press which not only animates parts of the face but also plays sound. 

Through this sketch, I got to look at the playOscillator() function which allows us to play with frequencies and amplitudes. I also explored the push() and pop() functions, they work together to save and restore the drawing style and transformations of the sketch. This is particularly useful when you want to apply certain transformations or styles to only a part of the sketch without affecting the rest, in this case, these functions are used to shift parts of the face back and forth before and after mouse press. There were a couple of easeOut functions this sketch utilizes, helping to smooth the animations. Something else I found very interesting about this sketch was how based on where you pressed your mouse, the frequency of the sound that plays is determined by the the mouse's horizontal position (mouseX) on the canvas, moving the mouse to the left edge of the canvas sets the frequency to 100 Hz, and moving it to the right edge sets it to 500 Hz while the amplitude is determined by mouseY, max volume at the top of the canvas and min volume at the bottom of the canvas. While looking through the code, I saw the lerp function and remembered using it in one of my old sketches but I kind of forgot what it does. The function is used to find a value between two numbers based on a percentage, commonly used in animation and drawing operations to smoothly transition between values, value1: The first value. value2: The second value. amt: The amount to interpolate between the two values. This is a number between 0.0 and 1.0, where 0.0 gives value1, 1.0 gives value2, and 0.5 gives the midpoint between value1 and value2, depending on which edge of the canvas the mouse is being pressed, the face will also exaggerate towards that side. 

# Week 2
**Prepare a p5js sketch to display on a big screen**

[ims02-Jiaz](https://editor.p5js.org/jiaying0822/sketches/HVA8tqvW2)

**Description/Comments:**

I also found this sketch on OpenProcessing and similar to the sketch I found for week1, the piece also generates a different sketch every time and originally, the sketch animates the pots and plants very quickly so I decided to increase the wait time between each animation by increasing the sleep() value. I chose this sketch because I really liked the aesthetics with the colors and it was really calming watching the animations of the pots forming and the branches extending out of the pots. I also added a button that would allow the user to make the sketch full screen. This sketch uses a lot of math to draw the lines that eventually form the pots and branches and I would really want to spend more time adjusting and playing around with some of the parameters to understand better the math behind the drawings.  

# Week 3
**Data**

[ims03-Jiaz](https://editor.p5js.org/jiaying0822/sketches/Ym5U14iSN)

**Description/Comments:**

For this week’s sketch, I found this sketch of a monkey typewriting on a laptop. Looking through the code, the animation of the monkey typing on the laptop is achieved by switching between 2 images. As the monkey types, a bunch of the letters also fly towards the upper left side of the canvas. In the sketch, I added a full screen button like I did in my previous sketch. This sketch uses frames to determine the speed of the animation and so I decided to add a slider on the button of the sketch that would allow the user to adjust the speed of the animation. The slider value is defaulted to 15. The lowest value is 1 and the highest value is 60 where the lower the slider value, the faster the monkey will appear to be typing because the sketch will be switching between the 2 images faster and the opposite would be true if the value is set to a higher value. I also included localStorage for this sketch so that this piece will save the typing speed value that the user adjusted it to and if the user refreshed the page, the typing speed will be displayed with whatever slider value that had the last time. 

# Week 4
**video and cloud data**

[ims-04-Jiaz](https://editor.p5js.org/jiaying0822/sketches/iBJS9wAbf)

**Description/Comments:**

For this sketch, I tried adding a fullscreen button to the photo booth sketch that was part of the p5moExamples, while I was able to get it so that when the fullscreen button is clicked the sketch becomes fullscreen, I did have a lot of trouble with having the video size enlarge when the sketch is in fullscreen. Whenever in fullscreen mode, the video just freezes and I am not too sure why. The take button is also did not work, a message pops up saying "An embedded page at preview.p5js.org says fstorage_upload bad layer" when I click on the button.

**Final Project Idea**: 

For my final project I hope to develop a digital journal where I and/or my users can upload and take pictures or videos of some of their favorite memories and have a space to write about that memory just like how one would for an actual journal. I might want to explore different filters or interactions where the user can place stickers and decorations around the image of their choice by clicking on the screen. I am also thinking that with every new image or video addition, it will update the current video that is playing on the screen, which will essentially be a video of the current collection transitioning into the next image/video (something like a slideshow that will be looped?)There can be buttons to pause and resume the slideshow and for the user to revisit their written journal of that particular memory. 

In terms of plans, I would like to first have a sketch of how I would like the user interface to look and also take a look at similar examples that others might have done and trying to build a prototype of the basic idea by next week. I would also like to get some user testing and feedback once I have most of the project done so I can make some tweaks and changes. 

# Week 5
**Status**

[ims05-Jiaz](https://editor.p5js.org/jiaying0822/sketches/ONt2F3M9G)

**Description/Comments:**

For this week's homework, I started working on some of the features that I want to include in my final project (I did end up changing my idea for the final a little but I am still trying to do a digital journal kind of thing). My updated idea for the final still includes the user uploading or taking pictures of some of their favorite memories and allowing for them to write a short journal entry about the picture/memory. The new part is that once they have taken/uploaded the picture, the picture will be added to a collection of black cards (one card for each picture) and these cards will shuffled and place out of order (not in the order they were added). Ideally when the user has added more than 2 pictures, they will be encouraged to click on one of the black cards, allowing them to revisit one of their previous memories they have journaled about. This last part is what I tried to work on for this week's homework. In my sketch right now, I have a black card and a small text area for the user to write their journal entry and on the bottom a button to submit their entry. For the example, I have already added an image file to my sketch just to test out this feature. Because I am kind of working backwards, when the user sees the black card, they should have already typed in and submitted their journal entry for what picture they took. Right now, if the user submits whatever they typed in, the text will appear on the card and if they click on the card, the text changes to some instructions which tells them to hold and drag their mouse to reveal the image/memory. For this part I wanted to achieve a scratch-off effect, where as the user scratches (holds and drags), the card will slowly reveal their image. The are still some details that I would like to add in and change if I have the time, such as changing the stroke/brush for the scratch-off effect and maybe experimenting with WEBGL to achieve a card flipping effect (one side for the journal entry and the other side for the image). However, I by next week, I want to have more of the bigger layout and other features of the project done first and then I will work on the smaller details.

# Week 6
**Status**

[ims06-Jiaz](https://editor.p5js.org/jiaying0822/sketches/D9CuGjBf64)

**Description/Comments:**

I create a digital journal where the user can take pictures and write a little something about the image. Each time the user takes a picture with the snap button, the image they took will be updated and displayed on the canvas. They can also click on the images to flip them to the other side to display the journal entry they wrote for the image. They can also delete the most current image by hitting the delete button and also shuffle the images with the shuffle button. I got most of what I had initially imagined for my final but there is still an element that I didn't have the time to add in like the scratch-off effect which I wanted to add after the user shuffles the images. I already figured out how to achieve the effect through last week's homework but still need to incorporate it into my final sketch. Additionally, I also tried to do a slideshow animation for the images already captured but ran into some problems. The console logs saws that the images are being looped through (because I want to display each one), but for some reason, it just wasn't showing any changes on the canvas. I think it will also be nice if I used localStorage to save all the pictures and text so that the user can revisit the page and still see them there and continue building on it as they would with an actual journal.



