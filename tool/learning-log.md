# Tool Learning Log

## Tool: **Kaboom**

## Project: Avoid The Obstacales



### 10/26/26:
*  I used <a href = "https://docs.phaser.io/"> Phaser Doc</a> to learn what phaser is used for. I also used <a href= "https://github.com/phaserjs/phaser"> this link</a>.
*  I read about the skills in the github repo. I learned about how to make sounds, make sprites, camera effects, etc. In js bin, I tried the camera effects. The code was this:
  ``` javascript
cam.setScroll(200, 100);
```
This would set the camera to look at another part of the world.
* A question I have is would this world be 3D and would this world have different parts?
* Next time, I might mess around with making sprites in js bin. I don't know if its possible to actually see if it works though if it's in js bin.

### 11/7/26:
* I decided to switch to kaboom.
* I first decided to look at the kaboom tutorial. In this tutorial, I saw a 

### 11/21/26:
* I learned how to create sprites in kaboom. I tried this in my ide, specifically the kaboom-tinkering.html file. 
* When I was making the sprite, it wouldn't pop up no matter what I tried, but then I realized I had to actually get an image of the sprite. 
* I used <a href ="https://kaboomjs.com/play?example=add"> Kaboom Playground</a> to look at the code and find out what was missing. 

  The final code was: 
  ``` JS
          kaboom()
            loadSprite("burger", "sprites/burger.png")

            const player = add([
	sprite("burger"),   
	pos(120, 80),     
	rotate(0),        
	anchor("center"), 
        ])
  ```
It's still pretty messy, but this is what it looked like:
<img src="imgs/LL3.png" alt="alternatetext">

### 11/28/26
* I learned how to make a sprite move in kaboom.

### 12/5/26
* I learned how to make obstacles in Kaboom. 
* I first started with the kaboom template. I then saw how to make obstacles with the kaboom playground.
* I added 


<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
