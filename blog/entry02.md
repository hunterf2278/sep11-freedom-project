# Fantasy Game
##### 12/18/26

## Content: 
Over the course of these past few weeks I have continued testing out my tool, kaboom, to  make my Fantasy game. I was really exiccted to learn more about my tool in order to build this game that was inspired by my CYOA project in Sep10 last year. Since my game idea is more complicated then anything I have ever done in SEP, due to the fact that I am going to give my user options so they can proceed how they want in my fantasy world. I needed to make sure that I learned my tool so that I knew exactly where to start when finally building my game.

In order to do this, I decided to see if I could create moving objects in my game, because I wanted the user to have the option to jump over obstacles to make things more exciting. SO I decided to make the rectangle that I added previously, move. I looked at the tutorials in the [kaboom.js](https://kaboomjs.com/#add) website. The code they gave me to do this was...

```
move(LEFT, 240),
```

So I had to incorporate this into my rectangle code, so it looked like this:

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

Now when I open up my game, my rectangle automatically slides to the left, and I am very proud about that. My next step was to finally add my own sprite to actually jump over the moving rectangle. So, I knew that I had to download an image from the internet to use, make it a "png"  then add it into my IDE and use the image in my code so it appears. The image I chose was...

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/778e56d8-95ce-4279-ade5-758b26020711" />

I chose this image because it was naruto, who is one of my favorite anime characters. Then I downloaded it into my IDE using this code
`loadSprite("naruto", "./sprites/naruto.png");` . I also had to   change my previous code with the circle, so it was...

```
add([
    sprite("naruto"),
    pos(100, 100),
    scale(5),
    rotate(40),
    color(0,0,225),
   ])
```

I finally was about to load my sprite into my file. So overall, I learned how to make objects move using kaboom, and upload files into my IDE to use.

## EDP:
I am now in the third stage of the engineering design process. This stage is all about officially tinkering with your tool, seeing what it is capable of and discovering the different components or elements included in it. For example, I learned how to add shapes, such as a rectangle, and make them move. Now, I will continue to be in this stage for the next couple of months so that I know everything [kaboom.js](https://kaboomjs.com/#add) can do and will be able to use it to create my game. 

## Skills:
Throughout the course of this month, one skill I have learned is **Decomposition**, which is  breaking down big problems into smaller problems. That will slowly get me closer to finding a solution. The next skill I need to focus on mastering is **Time Mangament** when learning my tool. 

### Logical Reasong
I developed this skill when actually thinking about my next steps when tinkering with my tool. For instance, I thought about my audience and how I wanted them to feel when they played my game. I wanted them to be excited, and eager to continue playing so I had to make my game engaging. That is why I chose to add obstacles that the user's had to overcome, then they could mk=ake choices about what path they wanted to go or what bosses they wanted to face. My first obstacle was a basic one, a moving rectangle that the user would have to jump over once in a while, or jump over multiple times in a row. 

###  Time managment
During these past couple of weeks, I was very busy with other work from other classes, including other homework from SEP. I was very overwhelmed and would put off my learning logs till the last minute. The learning logs also never took that long, so I almost always put them off. However, i noticed the problem with creating my Sprite was taking longer then a day, and I didn't even have time to figure out the problem.  This made me even more stressed, and I decided that I won't ever do that again. I don't want to rush to figure out the problem or not have the time to fully figure it out at all. I want to be more prepared and not stressed. 

## Summary 
In summary, I am excited to  get started on building more obstacles and overall expanding my fantasy world through the different components of kaboom. 




[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
