Improvements
- Land of the Jolly Tan: 43F
    - Improved cloud handling (max speed of 127 before it overflows to -128)
    - Improved block duplications
- Can always get a Yoshi from Salty Roasted Peanuts
- Dragon coin glitch does not work in this hack
- We need to get dragon coins in 5 levels
- Yoshi Wing level (1C8) is modified


New tricks
- Yoshification with Line-guided sprites
- Gray platform glitch
- Hypercloud
    - This game allows Lakitu's cloud to go up to 127 or -128 speed, with <> held. I'm honestly not sure why. It's used several times.
        I think this is the fastest we've seen Mario go, ever :-)
- Stunning Piranha Plants
    - Unused in the original game, Classic Piranha Plants will spawn Reznor when stunned.


Cool Kickin' A
Wings exit.
Duplicating the key block is very precise. We need Mario's Y to be low enough that he doesn't hit the block, but high enough that the Baby Yoshi gets lodged.
Things are complicated by the red shell. While Yoshi is swallowing it, the duplication will not work because the shell hits it.
After the duplication, we clip into the ceiling with Yoshi to get out.
Sprite slot parity of the spawned wings determine which one Baby Yoshi eats and how soon.
The wings level is heavily edited and is basically a full level in its own right. Fortunately, we can clip out of bounds to get to the goal sphere.
A lot of time could be saved here if either: a) We can clip out to the orb with Yoshi, or b) we can zip down below the camera. I couldn't make either work, sadly.

Cool Kickin' B
If we slam the ground to the left of the key block, the shell will never hit the block. Argh!!

SWITCH'S YELLOW, YO
Timing a ice block throw nets us two Yoshi's, which cuts the growth timer in half, saving some frames.
We then land on both Yoshi's. This lets us jump off Yoshi, and if the visible one dies shortly thereafter, we spawn at the original Yoshi's position.
This is used to clip through the floor.
Luckily, this lets us keep the Yoshi, since we need him for the next level.

Siberian Precipice A
A nice Reznor boss kill break. The approach is simple since Classic Piranha Plants (unused in the original game) spawn Reznor when stunned.
The sprite slot management was quite challenging.
Recall that Reznor must spawn in slot $07, and slots $04-$07 control the Reznor death counters.
Yoshi spawns in slot $03, unofrtunately; so we need other useful sprites in these slots. I chose the Jumping Piranha Plant, since it uses the
Reznor counter for its aanimation frame. To get it into slot $05, I kill the blue koopa with a little loss of time.
The Downward Piranha Plant spawns in slot $07, so we have to destroy it to free up the slot for Reznor.

At the end, we double-eat the cape so we have a spare one. Will be useful later.

This level went through many improvements and I spent quite a few days here. There may be a faster sprite slot management strategy than this, but I couldn't find it.

### Efficient Heat System 
Koopa spawns in #08. Stun it twice to get naked koopas in #07 and #06. 
We double-tongue #06 and use #07 to damage us. 
There is a Ball'n'Chain that we DO NOT want to go into either #07 or #06. 
Cape spin to #07 koopa and kick the shell so it stays alive for the ball'n'chain and fish to spawn. 
Keep Koopa #09 on screen so the fish does NOT take its slot.
BALL'N'CHAIN: #04 
KICKED SHELL: #07
FISH: #06 
KOOPA: #09 

Keep fish and koopa on screen at once.
$151C is used by the ball'n'chain to set its rotation high byte
PAINFUL!!!!!

