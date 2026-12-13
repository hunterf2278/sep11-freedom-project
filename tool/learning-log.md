# Tool Learning Log

## Tool: **Phaser**

## Project: **Fantasy game with CYOA inputs**

---

### 11/3/26:
* First, I looked at the guides and tried to describe my own mini phaser game. I did this by adding  Javascript code into my game.js file. 
* I added a game background color, which was red. Next, I added the game dimensions which were 800 for the width and 600 for the height. 
* I added some text and actually  created the game by using const game = new Phaser.Game(config). This helps create the game. 
* I even added code, such as more text, into  my index.html. However, when I tried to  use http-server it didn't work, so that made me very confused. 

### 11/7/26:
* Today, my goal was to finally get my phaser game to work. it wasn't working yesterday so I waited until the next day to cd into the repo and do `http-server` again. Thankfully, it worked this time. 
* However, my background was black when my code stated that it needed to be blue
* So, first I decided to change my code so that instead of the color being `blue`, it was `#0000ff` which means bright blue in hexadecimal color code.
* It still didn't work.
* So i watched some tutorials and they told me that I should add `this.cameras.main.setBackgroundColor("#0000ff");` into my code  under `create: function ()` and it finally worked.
* Then i decided to change my width and height to 400 and 300, and it worked. Then I had to change the dimensions in my `this.add.text` code so that it would fit my whole message
* So I changed it to 100,100 and that worked.

### 11/14/26:
* I have just started exploring and tinkering with another tool, kaboom.
* I learned how to start my game by using  kaboom(); and also instead of using a bean avatar, I learned that I could just use a circle as a temporary avatar. 
* I started experimenting with changing the postion of it by chnaging the values in pos(x,y), such as changing them from pos(100,150) to pos(200,150). The smaller the x-value gets, the more my circle moves to the left, and the bigger it gets, the more it moves to the right. 

### 11/23/26
 * Today my goal was to create a setup for my avatar.
 * I looked at the tutorials and the code  for how to make it
 * I saw that you firts needed to make a rectangle using `add([])` then `rect(width(), 40),` which means I addded a rectangle with a width of 40. 
 * then I used the `pos()` feature to give it a  height of `-50`  and the `body()` to make it a physical object in my game.
 * I also gave my rectangle some color by using `color(127, 200, 255),` which made it a light blue

 ### 11/28/26
 * Now my next step was to add another moving obstacle into my game and make my avatar jump.
 * so I added another rectangle into my code with the same features i used for my last rectangle.
* I made the rectangle, but added another feature knwon as ` move(LEFT,240)` which moves my rectange to the left and it worked.
* Then the `anchor()` feature allows for me define the origin point for positioning
* Next I added `onKeyPress("space", () =>` which will make my avatar jump everytime I touch the space bar, however it didn't work. 
* I don't know  why. I have a feeling its becuase I dont have a `sprite`, im using a circle as a replacement
* But I am not sure how to add a  `sprite` so I will look at more tutorials to figure it out. 

### 12/13/26
* my next step was to add a sprite into my game so that the commands I added in my code before would work
* I tried looking up videos and tutorials before but they were alll confusing, however, they did give me a hint that I can download an image from google and use that as my sprite. 
* So I searched a picture of one of my favorite charcetrs, naruto, I found an image of him and downloaded it into my IDE. 
* However, when I changed my code so it said ` loadSprite("naruto", "./sprites/naruto.png");` and `sprite("naruto"),`with a `pos(100,100)` but it still didn't work.
* When I did control + shift + "j" it said the error was "it failed to load an image from ""./sprites/naruto.png" and I didn't understand what it mean't.
 

<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
