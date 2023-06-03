For U32 we are required to have a graphical representation of a sport pitch when the user is creating a formation. For this spike there are 3 things to consider.
- How we can display a pitch on the screen and be able to click on the pitch which would allow us to add a player where the user clicks.
- How we can add a "x" which removes the associated player on the canvas
- The type/format of the formation to store in the database so the formation can be recreated when saved

To explore this I started looking at HTML canvas which another team member has suggested when we were thinking about this task during the previous sprint. HTML canvas uses JavaScript to draw lines, shapes, text and more on to a dedicated canvas element. For example you could start a specific point (eg. (120,240)) inside the canvas and then draw a line to a different point (eg. (200,340)). Using HTML canvas could allow us to draw the pitches on canvas client side.

Pros:
- Easy to define where to start and finish drawings/shapes
- Can save results of canvas as .png or .jpg

Cons:
- Resolution dependent: Canvas may become blurry if the size is changed
- Not very easy to scale if the user is on mobile/smaller screen.

In terms of adding a player where the user clicks this was found to be relatively simple with JavaScript and can also be done by clicking on any type of HTML element and not just a canvas. You can find the dimensions of the clickable element using the getBoundingClientRect() method and then for example to find the x co-ordinate where the user clicked you use the click event with its clientX attribute and subtract the rectangles left attribute. To add a player where the user clicked you can just use JavaScript to create the player element and then add styles to position it in the correct place using the values found previously.
This is also very similar for the case of adding an "x" button to remove the player. The button can be created using JavaScript and then positioned correctly with styles.

After realising you didn't need a canvas to be able to click on and add a player icon to it. I started looking into making images clickable on the screen to be able to add players to it. The idea would be to just store images of the sport pitches and display those instead of drawing them with canvas. This was found to have worked just the same as using the canvas with the ability for the player icon and remove button appearing just the same with the canvas. Since the image of the sport pitch wont change this seems like a good solution as we can just get the stored pitch image and display it easily.

Using images Pros:
- Can just use a single <img> html element to display the whole pitch
- Reduces the computation of drawing the sport pitch every time the page loads
- Easy to re use the images

Cons:
- Still have to either create the pitches ourselves (using some external tool or creating them with the canvas and just saving the result of the pitch as an image file to be used later) or find images to use on the web

Storing the formation:
