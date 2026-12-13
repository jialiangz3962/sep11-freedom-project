# Tool Learning Log

## Tool: **q5play(physics)**

## Project: **Sports 1v1 game**

---

### 10/25/26:
Similar to all physics engines, q5play has basic shape codes, gravity, (x,y) positionings, movement, and collisions. Through the q5play website, I am able to use their documents through creating an account registered under an indie coder profile because I can't register as a student due to the need of class code. As a result, I am able to learn the basics of the q5play physics engine, as which includes the `sprite.x`, `sprite.y`, `sprite.diameter`, etc... Anyways, since writing all the code snippets is gonna take all day, and I haven't even learned how to get q5play on my IDE alongside not being able to find videos about q5play, I need to rely on the documents that q5play offers.

### 11/3/26:
I decided to switch my tool to Phaser, as I fin d q5play difficult to install and phaser is easier to learn as it has many tutorials posted on youtube unlike q5play. For today, I decided to follow the tutorial on how to make something basic on Phaser, downloading the zip files it gave me, and messing around with the code, putting stars into the sky. I'm still learning how to implement movement into phaser as I am gonna make a game involved with movements and scoring, but that task is to be tinkered with later. Today, I installed phaser and learned how to use its framework from my very basic knowledge of js.

### 11/22/26
In my codespace, I've updated my star and sky assets into something that could make the star move when the corresponded arrow keys are held down, using the conditionals that I took from phaser, I'm able to implement movement into my code. This is a step towards me being able to create a tennis game using a pan as a racket. My next step of me working on my phaser project is trying to implement a character that could move and add a pan to it. My goal is to correctly get a sprite and use it in my freedom project so that I don't have to do too much for my project and learn phaser in the process.

### 11/29/26
I saw that the star that I was using as learning phaser was going off of the screen inside of the 800x600 box that I got from phaser. So I thought that I didn't want this star to escape and then be lost into the middle of nowhere. I found from phaser documentation that there was a code call `Phaser.Math.Clamp` that would clamp the screen into the 800x600 and make it seem like a barrier the star cannot escape from. When the code was ran, I saw that a part of the star was going off the screen, so then I used `star.displayWidth` and `star.displayHeight` to cut the star off on its entirety and show the whole star without it going off of the screen. 

### 12/7/26 (the one that I didn't do (Sorry BIG MAC))
So I was looking at Ryan's goblin game project and an idea came to mind. Instead of having to reset play again by reloading the page, I wanted to bring the character or sprite back to the start by pressing a button on my keyboard. So after browsing through phaser documentations, I coded into my phaser sandbox the code.

```js
if (Phaser.Input.Keyboard.JustDown(keyX)) {
        star.x = 400;
        star.y = 300;
    }
```
So this was my phaser code right, basically if you press x, then the `star` that is my sprite, will reset position to the coordinates assigned to that line of code. My next step for learning my tool is to make it so that when I use my arrow keys diagonally, the speed of the star doesn't increase because of constructive interference, making it so that when the star moves different directions, it will remain the same speed. 

### 12/13/26
So I have some news to bring. My code was actually really confusing because when the reset was tried, it could only work when I was holding the down arrow button. The reason for that is because inside of my `update()`, I wrote the code inside of the closing curly bracket on my control of the down arrow. I also added something else to the `create()` part of my phaser sandbox. The code goes something like
```js

 keyX = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.X);

____________________________________________________________________________________________________

 else if (cursors.down.isDown) {
        star.y += 4;
      // resets the star back to starting position if x is pressed.
    }
    // resets the star back to starting position if x is pressed.
    if (Phaser.Input.Keyboard.JustDown(keyX)) {
        star.x = 400;
        star.y = 300;
    }
```
First off, I realized that the keyX in the position reset was not defined, however, the reset was still functionable. SO I used ` this.input.keyboard.addKey()` to add the input from phaser into my sandbox. Now, as for where I found the code from, obviously it was from phaser documentation. I get everything there. Furthermore, the code on the second part shows the seperation of the closing brackets. Before the changes, because the codee was inside of the same brackets as the cursor down, I could only reset when I was holding the key down. Now, I don't have to press anything besides `X` on my keyboard to reset the position.
<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
