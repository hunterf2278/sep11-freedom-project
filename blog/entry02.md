# Entry 2: Fantasy Game
##### 12/18/26

## Content: 
Over the course of these past few weeks I have continued testing out my tool, [kaboom.js](https://kaboomjs.com/#add), to  make my fantasy game. I was really excited to learn more about my tool in order to build this game that was inspired by my CYOA project in Sep10 last year. My game idea is more complicated than anything I have ever done in SEP, due to the fact that I am going to give my user options so they can proceed how they want. So, I needed to make sure that I learned my tool so that I knew exactly where to start when finally building my game.

In order to do this, I decided to see if I could create moving objects in my game, because I wanted the user to have the option to jump over obstacles to make things more exciting. So, I decided to move the rectangle that I added previously. I looked at the tutorials in the [kaboom.js](https://kaboomjs.com/#add) website. The code they gave me to do this was...

```
move(LEFT, 240),
```

Next, I had to incorporate this into my original rectangle code, so it looked like this:

```
add([
    rect(50,65),
    area(),
    pos(width(), height() - 50),
    outline(5),
    anchor("botleft"),
    body({ isStatic: true }),
    color(127, 200, 255),
    move(LEFT,240)
])
```

Now when I open up my game, my rectangle automatically slides to the left, and I am very proud and happy with  that. I also had to add the code that made my sprite jump and add my own sprite to aclly jump over the moving rectangle. First I downloaded an image from the internet to use, made it a "png"  then added it into my IDE and used the image in my code so it appears. The image I chose was...

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/4b8d88d3-2409-4bd7-a2ef-e12e14505c73" />


I chose this image because it was naruto, who is one of my favorite anime characters. Then I downloaded it into my IDE using this code
`loadSprite("naruto2", "./sprites/naruto2.png");` . I also had to change my previous code with the circle, so it was...

```
function naruto2(){ 
add([
    sprite("naruto2"),
    pos(100, 100),
    scale(5),
    rotate(40),
    color(0,0,225),
   ])

}
```

Then I incorporated the code that would make my sprite jump which is...

```   
   // Making sprite jump
onKeyPress("space", () => {
    naruto2.jump()
 })
```

Overall, I learned how to make objects move and jump using kaboom, then upload files into my IDE to use. However, my sprite never appeared in my game and no matter what I tried, changing my image, using a function for my code, nothing changed. So, that is my new goal when continuing to tinker, to make my sprite appear. 

## EDP:
I am now in the third stage of the engineering design process. This stage is all about officially tinkering with your tool, seeing what it is capable of and discovering the different components or elements included in it. For example, I learned how to add shapes, such as a rectangle, and make them move. Now, I will continue to be in this stage for the next couple of months so that I know everything [kaboom.js](https://kaboomjs.com/#add) can do and will be able to use it to create my game. 

## Skills:
Throughout the course of this month, two skills I have learned are **Logical Reasoning** and **Time Management**.

### Logical Reasoning
I developed this skill when actually thinking about my next steps when tinkering with my tool. For instance, I thought about my audience and how I wanted them to feel when they played my game. I wanted them to be excited, and eager to continue playing so I had to make my game engaging. That is why I chose to add obstacles that the user had to overcome, then they could make choices about what path they wanted to go or what bosses they wanted to face. My first obstacle was a basic one, a moving rectangle that the user would have to jump over once in a while, or jump over multiple times in a row. 

###  Time managment
During these past couple of weeks, I was very busy with other work from other classes, including other homework from SEP. I was very overwhelmed and would put off my learning logs till the last minute. The learning logs also never took that long, so I almost always put them off. However, i noticed a problem  that I would sometimes forget the learning logs and have to rush to get it done late in the afternoon. This made me even more stressed, and I decided that I won't ever do that again. I don't want to  get stressed and rush, then risk only putting half effort into my learning logs. 

## Summary 
In summary, I am excited to  get started on building more obstacles and overall expanding my fantasy world through the different components of kaboom.




[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
