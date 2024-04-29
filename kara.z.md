# W1

## **Find a sketch that tickles your fancy:**

kara.z -- [ims01-kara.z](https://editor.p5js.org/karakkzzk/sketches/LYvffn-eM)

**Comments:**
> * The author utilizes a set of rules for the automated placement of stairs and floors, and enhances the structure with random decorative elements.
> * Key features: 
> > * - Building object that dynamically adjusts its form in response to user interactions (mouse clicks) to trigger the generation of new structures.
> > * - Shader: adapted from https://openprocessing.org/sketch/1605869 to create a distinctive, stylized aesthetic reminiscent of pixel art or early computer graphics in the final render.
> > * - Balance between randomness and structure.
> > * - Challenges conventional notions of space and structure but also invites viewers to imagine the endless possibilities inherent in procedural generation

# W2

## **Change the code to make this sketch adaptable to all screen sizes**

kara.z -- [ims02-kara.z](https://editor.p5js.org/karakkzzk/sketches/OcjJ4foZE)

**Notes:**
> * Dynamic Adaptation to Canvas Size
> > * Responsive Canvas Dimensions: I set the canvas width (cw) and height (ch) to automatically match the browser window's dimensions using windowWidth and windowHeight. This change ensures that the sketch scales seamlessly across different devices, maintaining its aesthetic and functional integrity regardless of the display size.
> > * Proportional Building Scaling: In the Building class constructor, I adjusted the calculations for the building's dimensions (this.xSize, this.ySize, this.zSize) to be proportional to the canvas size. This approach ensures that the architectural elements of the sketch scale in harmony with the canvas, preserving the intended visual proportions and relationships at any screen size.
> * Automated Scene Updates
> > * Timed Scene Refresh: To create a dynamic and engaging user experience, I implemented an automatic scene refresh mechanism. Utilizing the millis() function, I set up a system to regenerate the scene every 5 seconds without user interaction. This continuous refresh cycle introduces a sense of liveliness and change to the sketch, keeping the viewer's engagement by presenting new configurations and perspectives.
> > * Centralized Scene Generation Logic: By encapsulating the scene generation process within a generateNewScene() function, I've streamlined the approach to updating the sketch. This method allows for easy triggering of scene changes, both in response to the timed refresh mechanism and potential user interactions, enhancing the sketch's interactivity and versatility.
> * Responsiveness to Window Resizing
> > * Adaptive to Resize Events: Recognizing the importance of maintaining visual coherence across different window sizes, I incorporated a windowResized() function. This function responds to changes in the window dimensions, updating the canvas size and reinitializing the scene accordingly. Such responsiveness ensures that the sketch remains visually appealing and compositionally balanced, even as the display context changes.

# W3

## **Configurative Data**

kara.z -- [ims03-kara.z](https://editor.p5js.org/karakkzzk/sketches/Mtdn3z1CO)

**Github Page Link:** [Link](https://karakkzzk.github.io/ims03--kara.z/)

**Comments:**

> * This modified sketch is an intriguing expansion on the original "Event Horizon" by KomaTebe, enhancing interactivity and adaptability through several key modifications. Here's a breakdown of the changes you've made and their implications on the sketch's functionality and user experience:
> * Dynamic Canvas Sizing
> > * By setting the canvas size to windowWidth and windowHeight, you've made the sketch responsive to the browser window's dimensions. This ensures that the visual experience is optimized across different devices and screen sizes, a significant enhancement over a static canvas size. The windowResized() function further improves this by dynamically adjusting the canvas size as the browser window changes, maintaining the sketch's integrity throughout user interaction.
> * Date-Based Visual Variation
> > * Integrating the current date into the sketch's visual output introduces a dynamic element that changes daily. By using the day, month, and year to influence the background color and rotation speed, the sketch presents a unique experience each day. This temporal element adds a layer of depth, making each interaction with the sketch not just responsive to screen size but also to time.
> * Fullscreen Interactivity
> > * The addition of a fullscreen toggle button significantly enhances user engagement with the sketch. By allowing users to switch between fullscreen and windowed modes, you provide a more immersive experience. This feature is particularly impactful for visual sketches like this one, where the scale of the visuals can dramatically affect the viewer's experience. The button's dynamic label change ("Full Screen" / "Windowed") based on the fullscreen state is a thoughtful touch, improving the UI's intuitiveness.

# W4

## **Final project proposal:**
**Final Project Proposal: Redesigning and Enhancing the User Interface of p5VideoKit Demo Page**
* Introduction
> * The p5VideoKit demo page is a valuable tool for those interested in exploring video manipulation and interactive media within a web-based environment. However, the current user interface (UI) lacks intuitive design and accessibility, which can deter users from fully engaging with the tool. This project aims to redesign the UI to be more user-friendly and to implement coding enhancements that improve functionality and user experience.
* Objectives
> * Enhance Usability: Redesign the interface to be more intuitive and accessible for users of varying expertise levels in programming and interactive media.
> * Improve Aesthetics: Update the visual design elements to make the interface appealing and modern while ensuring responsiveness across different devices.
> * Increase Functionality: Implement additional features such as custom presets, more control sliders, and interactive tutorials that guide new users through the tool’s capabilities.
* Methodology
> * Research: Conduct a survey to gather feedback on the current UI and identify user needs and preferences.
> * Design: Create wireframes and mockups of the redesigned interface for initial testing and feedback.
> * Development: Code the new UI using a combination of HTML, CSS, and JavaScript. Integrate any backend changes needed to support new features.
> * Testing: Perform usability testing with potential users, gather feedback, and refine the design and functionality accordingly.
> * Deployment: Launch the updated website on a test server before final deployment to ensure stability and performance.

## **Optional_Change a p5 Video Library Effect:**

Original: [p5moExamples photo booth 70](https://editor.p5js.org/jht9629-nyu/sketches/5VKqK34Ps)

My version: [ims04-kara.z](https://editor.p5js.org/karakkzzk/sketches/aD2bqoiLh)

Modified Version2! [ims04-kara.z_ver2](https://editor.p5js.org/karakkzzk/sketches/tqrzTfi_7)

> Comments:
> * Introduction of Additional Visual Effects:
> > * In the original setup, the application featured only a slit-scan effect. To expand the visual capabilities and creative possibilities, I added two new effects: 'Pixel-Grid' and 'Mo-Pix-Chip-Grid'. These additions offer users a wider range of options for manipulating visual content, thereby enhancing the application's appeal and usability.
> * Improved User Interface with Explicit Control Buttons:
> > * The original code included minimal control mechanisms. I introduced separate buttons for each visual effect—'Slit-Scan', 'Pixel-Grid', and 'Mo-Pix-Chip-Grid'. This design choice was made to make the interface more user-friendly and intuitive, as users can now easily understand and control what effect they are applying.
> * Addition of Direct Photo Saving Option:
> > * To simplify the process of saving images, I added a 'Save Photo' button. This explicit control makes it straightforward for users to save their creations, improving the application's usability by making key functionalities more accessible.

Questions: 
* How are photos shared between users? Is there a server-side component or a peer-to-peer mechanism in place? How does the `dbase_group_observe` function facilitate the sharing of photo data?
* What is the role of the Firebase database?
* How does `dbase_group_observe` work? Firebase is used for real-time data syncing? How exactly is Firebase integrated, and how does it manage the state across different devices?
* How are photo lists managed and updated? What is the logic for maintaining the order of photos, and how is the maximum number of photos enforced?

## **Feedback via p5VideoKit issues:**
* **User Interface Clarity:** Some clearer navigation cues might be needed to better accommodate new users. 
* **More examples & Description of Effects:** Incorporating more examples and providing detailed descriptions of each effect can greatly enhance the learning experience. Detailed descriptions for each effect can help users understand what each function does, how it can be applied, and any dependencies or limitations it might have.


## **A brief summary of the past 4 weeks**

**New Techs**

One of the most exciting aspects of the course has been the introduction to the p5videoKit. Learning how to use p5videoKit, along with the p5moLibrary for cloud storage, and p5moExamples, has greatly expanded my understanding of how interactive and reactive art can be crafted and displayed on various screen forms.

**More Advanced Coding**

This course pushed me to not only refresh those skills but also to significantly expand them. The transition from using the p5.js editor to more advanced environments like VS Code, and integrating Git and Node.js into my workflow, was initially daunting. However, these tools have drastically improved my efficiency and confidence in handling larger projects.

**Applications**

Beyond the technical skills, these weeks have broadened my perspective on the potential applications of interactive screens. The idea of creating installations that can engage the public in real-time, transforming passive observers into active participants, is incredibly inspiring. This has sparked numerous ideas for future projects, particularly in how such technologies can be used for educational and social initiatives.

# W5

## Progress on Final Project:

Sketched out & iterated UI Draft based on need and function.

Figma Sketch Link: [Link](https://www.figma.com/file/GpHstNJSqj2o39VdnDC7du/P5VidKit_UIDraft?type=design&node-id=0%3A1&mode=design&t=NrS2DwKRLmZyn86E-1)

GitRepo Link: [Link](https://github.com/karakkzzk/P5VidKit-FinalProjectRepo-Kara)

## Updated Final Project

### Proposal: Utilizing ml5.js for Hand Gesture Controlled Abstract Visuals

The integration of intuitive interfaces in digital media is a burgeoning field, enhancing user interaction through innovative methods. This project proposes the use of ml5.js, a user-friendly machine learning library built on TensorFlow.js, to create a real-time hand gesture recognition system. This system will control abstract visual elements, providing an immersive and interactive experience for users. The application will enable users to manipulate visuals on a screen through simple hand movements, bridging the gap between traditional input devices and gesture-based interaction.

### Resources

[Mr Bean regression](https://editor.p5js.org/AndreasRef/sketches/4K_YGuMik)

[Handpose_Webcam](https://editor.p5js.org/ml5/sketches/Handpose_Webcam)

## Final Project Progress Update Log

### Log 1

* Reference visuals found and modified
  * “noPersp01” by KomaTebe [Link](http://openprocessing.org/sketch/1271843)
  * “tw_moebius” by KomaTebe [Link](http://openprocessing.org/sketch/1605344)

* Learned HandPose source code on ml5's website
  * [HandPose](https://learn.ml5js.org/#/reference/handpose)

* Researched examples of Hand Pose Controls
  * [Mr Bean regression](https://editor.p5js.org/AndreasRef/sketches/4K_YGuMik)
  * [Handpose_Webcam](https://editor.p5js.org/ml5/sketches/Handpose_Webcam)
    * **Event-Driven Programming:** The use of the .on("predict", callback) method demonstrates an event-driven programming style. This method sets up an event listener that updates the predictions array every time new hand pose data is available.
    * **Manipulation of Global Variables:** The predictions variable is used globally to store the hand pose data from the handpose model.
    * **Interfacing with Hardware:** The example illustrates how to interface with hardware components (like a webcam) using createCapture(VIDEO) and process this input through a machine learning model. This is important for applications that require direct interaction with hardware sensors.
    * **Graphics and Visualization:** Drawing keypoints on the canvas using the ellipse function teaches basic techniques for visualizing data points.
    * **User Interface Manipulation:** By hiding the original video feed and displaying only the canvas (video.hide()).
    * **Asynchronous Loading and Initialization:** The modelReady callback function, which logs "Model ready!", indicates model loading copleted. 
  * [Rock, Paper, Scissors with Handpose and KNN](https://editor.p5js.org/tlsaeger/sketches/xL2DrkcEb)
    * **Interactive Machine Learning:** Users train the k-Nearest Neighbors (kNN) classifier by providing hand gestures as input, which the model uses to learn and classify gestures like rock, paper, and scissors.
      * `let knnClassifier = ml5.KNNClassifier();`
    * **Dynamic Data Collection:** The example demonstrates how to collect data in real-time from the user. Users add training data by performing gestures in front of the webcam and pressing corresponding buttons.
      * `function rockPressed() {`
  `addExample('rock');`
`}`
    * **Real-Time Prediction:** The system classifies hand gestures on the fly and provides instant feedback by displaying the corresponding emoji.
      * `function classify() {`
  `knnClassifier.classify(predictionArray, (err, result) => {`
    `outputLabel = result.label === 'rock' ? '👊' : result.label === 'scissors' ? '✌️' : '🖐';`
  `});`
`}`
    * **User Feedback and Instructions:** The application provides instructions if no hand is detected in the camera's view, guiding users for better interaction.
      * `else {`
  `warning = "Please bring your hand into the frame and strike a pose.";`
`}`
    * **Visual Feedback:** It visually represents the keypoints detected on the user's hand, helping users understand how the model interprets their gestures.
      * `function drawKeypoints() {`
  `predictions.forEach(prediction => {`
    `prediction.landmarks.forEach(keypoint => {`
      `ellipse(keypoint[0], keypoint[1], 10, 10);`
    `});`
  `});`
`}`

### Log 2

**Attempt 1:** [MySketch v1](https://editor.p5js.org/karakkzzk/sketches/f8S6e7DSk)
* **What I did**
  * Added the default visual adapted from “tw_moebius” by KomaTebe [Link](http://openprocessing.org/sketch/1605344)
  * Added User Interface & style.css adapted from [Rock, Paper, Scissors with Handpose and KNN](https://editor.p5js.org/tlsaeger/sketches/xL2DrkcEb)
    * style.css
`*{`
  `font-family: sans-serif;`
`}`
`html, body {`
  `margin: 0;`
  `padding: 0;`
  `background-color: white;`
`}`
`canvas {`
  `display: block;`
`}`
`h1, p.credit{`
  `margin-block-start: 0px;`
  `margin-block-end: 0px;`
  `margin: 10px 10px;`
`}`
`h1{`
  `margin-bottom: 2px;`
`}`
`p.credit{`
  `font-size: 1.2em;`
  `margin-top: 2px;`
`}`
`a:visited{`
  `color: blue;`
`}`
  * Added Zoom in&out function - IT WORKED! - I tweaked it a couple times but i didn't log it
    * My Codes: `function detectGestures() {`
    `if (predictions.length > 0) {`
        `const indexTip = predictions[0].landmarks[8]; // Index finger tip`
        `const middleTip = predictions[0].landmarks[12]; // Middle finger tip`
        `// Log for debugging - check in the browser console`
        `console.log("Index Y:", indexTip[1], "Middle Y:", middleTip[1]);`
        `// Assuming you want the index finger significantly higher than the middle finger`
        `if (indexTip[1] < middleTip[1] - 50) {  // You might need to adjust this threshold`
            `currentVisual = "newVisual";`
        `} else {`
            `currentVisual = "moebius";`
        `}`
        `// Map the distance so that a larger distance results in a larger zoom`
        `let distance = dist(indexTip[0], indexTip[1], middleTip[0], middleTip[1]);`
        `zoom = map(distance, 20, 200, 1, 2); // Zoom in when distance increases`
        `zoom = constrain(zoom, 1, 2); // Limit the zoom level between 1 (min) and 2 (max)`
    `}`
`}`
* **My Next Steps**
  * Add in the other visual
  * Figure out a way to make the transition smooth between the two
  * Tweak the two to make the background color / lighting consistent

### Log 3

**Attempt 2:** [MySketch v2](https://editor.p5js.org/karakkzzk/sketches/VvAEyeQ0l)
* **What I did**
  * Added the NEW visual adapted from “noPersp01” by KomaTebe [Link](http://openprocessing.org/sketch/1271843)
  * Added a FULL SCREEN Button - but the fonts are not consistent in this version so i changed it in the style sheet on my next version
  * Tried to use a gesture to draw new visual but failed.
    * I tried to use the finger pointing up gesture to draw the new visuals but it did not work, so I changed it in my next iteration.
    * My Codes: `if (indexTip[1] < middleTip[1] - 50) { `
            `currentVisual = "newVisual";`
        `} else {`
            `currentVisual = "moebius";`
        `}`
* **My Next Steps**
  * Try to figure out how to draw the new visuals

### Log 4

* **I did not save the TOO MANY attempts but I did the following**
  * I switched to the Scissor gesture to draw the new visuals, it works a bit better but sometimes when i was just trying to perform the zoom in and out function it will trigger the draw new visual function
  * I fixed the fullscreen button's UI design so that it will match the other one and overall pleasure for my (and users') eyes
  * I changed the background color and lighting settings to make the two visuals consistent, that way when it transitions between the two it will not seem glitchy and unpleasant
  * I also added a window resize function for the fullscreen function

### Log 5

**Attempt No.I CANNOT COUNT:** [MySketch v3](https://editor.p5js.org/karakkzzk/sketches/ZnlZtj9cO)

* **What I did**
  * The draw new visual function worked this time - I also encountered an error where I will have to keep the gesture for the new visual to stay on the screen without changing back and I realized the problem is with the logic so I fixed it.
  * The Zoom in and out function works pretty well this time.
* **My Next Steps**
  * I want it to switch back to the default visual with another gesture.

### Log 6

**My Final Iteration!!** [Kara_Final](https://editor.p5js.org/karakkzzk/sketches/2ruTzbg66)

* **What I did**
  * It took me a few attempts to figure what sets of gestures i should use for drawing the new visual and the default visual without the two affecting each's performance - and I finally landed on the palm up and down gestures, and used the orientation of index finger and alm to do it.
    * I also tried thumb up and down function but it will affect the zoom in and out function so I gave up on this.
    * I also tried adding thresholds for how many frames the gesture should hold before the function draws but it didn't work very well so I also did not move forward with this.
  * I changed the instructions to make it more clear to the users.
  * Also other small tweakings to make it more fun and pleasant. AND There goes my final project!!

* **What I wish to do after the class ends **
  * I felt like there are more potentials to the hand pose controls than what I am doing right now (of course) and I wish to dig into it more.
  * Keep iterating on this to make it more smooth and add in more visuals and try out other ways to switch or play with the visuals or animations.
  * Keep learning ml5 it's fun.
 
## Thanks for the amazing semester I learned a lot!
