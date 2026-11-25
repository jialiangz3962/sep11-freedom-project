# Entry 1
##### 11/15/26

### Content 
The tool that I have decided on is `phaser`. My first choice of a freedom project tool was `q5play`, but because the installation was difficult, making it hard to implement on my codespace, I switched to phaser along with my freedom project partner Helen. The reason why I am using phaser and had the idea of using q5play is because I was thinking of making a project that included physics and also game mechanics. The ways that I have tinkered with phaser is by obviously installing it onto my codepsace, take starter code from the phaser website, and using different sprites that I downloaded from their webpage onto my codespace in order to make a layout and a canvas of something that I would use to make a game. From my learning log, my creation from tinkering with phaser was a sky and a star in the middle of it using javascript. 

The starter code that I used was 
```js
 var config = {
    type: Phaser.AUTO,
    width: 800,
    height: 600,
    scene: {
        preload: preload,
        create: create,
        update: update
    }
};

var game = new Phaser.Game(config);

function preload ()
{
      this.load.image('sky', 'assets/sky.png');
    this.load.image('star', 'assets/star.png');
}

function create ()
{
    this.add.image(400, 300, 'sky');
    star = this.add.image(400, 300, 'star');
}
```
You might be confused about the assets of star and sky, I downloaded the pngs from phaser and used it to create a base frame that I could possibly implement sprites into. 

From tinkering, I used an 800x600 background to just creat esomething from phaser. The code uses functions and has three parts to it using preload, create, and update, using the update the game constantly changes and I can use arrow keys as it is the inputs that I could use in my game. The `var game = new Phaser.Game(config);` also sets an initialization of the code taht I could use to help support the making of my game easier. 

The game that I'm creating is a tennis game where the player 1v1s bots and the game uses phaser game physics along with using pans for rackets and then a regular tennis ball. The purpose of the game is to inspire people to play more tennis as they find funny variations of the sport to find the sport more interesting.

### Sources
The tools that I have considered using was [three.js](https://threejs.org/) for graphic desinging to implement into a tennis game, [q5play](https://q5play.org/learn/) for physics for the tennis ball, and then finally [phaser](https://phaser.io/), the one that I'm using right now, which offers me varieties of things to implement for a tennis game that uses a pan.

### Engineering Design Process
The current EDP (Engineering Design Process) I am on is the tinkering solutions with phaser, researching how to work with phaser and how it is compatiable for the tennis game I am going to be making with my partner. My next step of the EDP is to work on brainstorming what code is going to be used for possible solutions of successfully implementing phaser into a tennis game that uses a pan.

### Skills 
Two skills that I have improved while working on leanring phaser is to embrace failure and having a growth mindset. Because I am tinkering my phaser tool, I should be used to having setbacks, and I did have setbacks. After putting in the starter code, I had to implement more images that acted as sprites. For the growth mindset, I needed to learn more in order to actually learn how to use phaser more. Overall, the skills that I have practiced throughout using phaser is valuable to everday life, as in the future there are guaranteed to be setbacks and I am going to have to learn from it.

[Next](entry02.md)

[Home](../README.md)