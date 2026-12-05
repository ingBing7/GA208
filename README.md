# GA208
## Devlogs

### Minigame 1 Devlog!

Sjofn Quist, They/Them or He/Him

Initially, my plan for this minigame was actually a little too complex for what it actually turned out being. I tend to get in my head and overdo the plan in my head, as I wanted to have 2 different scripts that reference each other, one to handle the player movement and inputs, and one to handle updating the UI and instantiating the plants prefabs. While I could do that, and in a seperate project I have, for the scale of this project, that was a little unnecessary. I only needed one script. I acknowledge this probably isn't the most optimized way to handle it, but for this project I figured it would work. I used the New Unity Input system, and I call the specific inputs I need, move and plant in my case, within this script. When the player presses any of the Move Keys, AKA WASD, the players pushed in the direction of their input by multiplying it by 5 and applying that force/velocity to their rigidbody. As for Planting, when the plant input is called, in my case space, the code checks if their seed float is bigger than 0. If it is, it instantiates a plant prefab I have set up in the unity editor at the players transform. Then, it subtracts 1 from my seedsLeft float and adds 1 to my plantsPlanted float. After this, it updates the UI to the new value of the respective floats.

rewrite.

In another project, which is a convieniently very similar game to this one, I handled the spawning of the plants in a different script attached to a plant pot prefab. This would set a seed gameobject to active within the prefab. I did this as I needed multiple pots that all spawn their own individual seeds that can be grown at different rates. 
The link to that game is here: https://ingbing.itch.io/the-plants-are-on-steroids

### W1 activity
#### W1 Exercise

Q1
10

Q2
2

i is our counter, we start at 0. We add by one each time - 'x += 1;' - and we add  until i is equivelent to 2.

Q3
Prints "hello world" in the debug log in the unity editor every frame since it's in the update function. 
Very very fast "hello's" to the world.

Q4
MonoBehavior 

Q5
At the start of the script, it converts 10 into a parameter and replaces any instance of 'x' with it. The debug log will read "x = 10"

Q6
10 is "int x" within the 'private void PrintMessage (int x)' line. It is a parameter, and will be subbed into any instance of x in the function. '(x = " + x);' is the debug log string, the line of text the debug log will display in the unity editor. 

Q7
Transform with a capital T is the class "transform", not the actual objects transform. This line of code isn't referencing a specific objects transform, and will then give an error. 

Q8
_playerTransform.Translate

Map!
<img width="1936" height="1262" alt="W1_DiagramForGame" src="https://github.com/user-attachments/assets/9c871467-2327-48ef-b4b9-89bf8d116710" />


### W2
#### Lecture Notes

Make sure to fork the correct repository every week for the minigames lol oopsies. Main repo - this repo - cannot be built, which is why it resulted in the weird build error I experienced. ,:P 
Make sure to rewrite Devlog 1 so it's more accurate to the prompt. Lay out how the map I drew in class on week 1 connects to the code I wrote. 

W2 preparation quiz review

Prefabs exist so we can make copies of them before they're in the scene. Transform.x just. Isn't a thing. Transform.position.x is!

If I'm ever confused on a function/method, go the MonoBehavior documentation page. To receive collision messages, both of the GameObjects must have colliders AND at least one of the GameObjects must have a Rigidbody component.

Static methods and variables

Random.Range will select a random number from a specific range, like 30-40 or 1-100. It does not require a specific object. 

Diagram For Game

<img width="2169" height="1436" alt="W2_DiagramForGame" src="https://github.com/user-attachments/assets/08a1df5a-e56c-40e0-9f6b-edb1a6cfec26" />

### W3
#### Lecture Notes

C: :3 :P :D :V :T :P :L :Y :O :B :X :S :1 :7

Vector3.down/(0, -1, 0) is a static method, which means it can be used directly with the class name without creating a new Vector3 first. You don't need to define it, it'll know what it's doing. 

Inheritance is when you have a parent script that has children scripts that are able to call methods from the parent script so as long as they are public or protected. Sometimes child classes can be parents of their own children scripts. A lovely family.......

This can be used for various enemy or NPC AIs, giving them shared methods such as walking or making noise, but also giving them the ability to have unique abilities like fighting or eating grass. It's more optimal than using multiple unqiue scripts on every NPC or Enemy within the game. It also helps with organization and prevents you from making 10000 changes across all your different NPC scripts, as you can just make one single change in a parent script.

States can be super useful for giving an NPC certain actions in regards to the player. It might have a sleeping, walking, and foraging states, and it can't be in two at the same time. The NPC might walk towards the player when they come close or become disinterested in them and forage in some nearby bushes when the player is further away. Perhaps if the player is far away for a longer amount of time, they'll enter the sleep state. You could use bools for this, but it'd quickly become unorganized and introduce the possibility of a bug where two or more states are active at once. Creating a state machine for this helps eliminate these issues from occuring.

#### Diagram for W3 minigame

<img width="2169" height="1436" alt="W3 diagram" src="https://github.com/user-attachments/assets/c9b1d4e7-945c-4f49-b2af-0a45b64bb04b" />

### W4
#### Lecture Notes

Vectors and Transform components

A scalar is a single value: speed, distance

A vector is a list of values: in 3D simulators, often 3 scalars representing something ongoing on all 3 axes.
Displacement => distance on x, y, axes.

Most common usage: displacement in 3D space. You can visualize these as arrows pointing from location from another. The (x,y,z) components ytell you how far you traveled on each axis. 

Coordinate Spaces

A coordinate space is a relative space that Vectors live in.

Rotate the muskrat and his local space is no longer in line with the global space.... So sad. 

transform.position += moveAmount; will move the object relative to the world.

#### DevLog

My new line of code moves the Muskrat correctly as it moves it forward relative to the Muskrats coordinate space. Using the transform.translate function, the game will read the Muskrats local space over the global space, pushing it forward using the Muskrat object rotation instead of using the global space's Vector3.forward function. 

### W5
#### Devlog

### W6
#### Lecture notes
From a software design perspective, the "User" will always be another programmer who will be collaborating with you on your code. AKA, other people who will be USING your code.

You need to have a virtual method in the parent class to override the method in a child class.

In the W4 bird minigame, the "panic" Method would be a good abstract method, as it's empty so the child class can have their unique response to it.

#### In class demo notes
By having the inventory system be handled by the player class, it causes the inventory to become tightly coupled with the player. This makes it very difficult to expand upon the inventory, and it's extremely inconvienient for non programmers on the team to actually access and edit the inventory and potentially tune it. 

Saving each item as prefabs is also inconvinent, as it creates a lot of overhead and clutter for storing the information about each item. 

Using Scriptable objects is the most convinient option, as it enables these stats/data points to be edited directly in the Unity editor. It is not hard coded, and it is easy to add more items without needing to write any code.

#### Activity part 4
Hatsune Miku Rythm game 
Scriptable objects would be

#### Devlog

### W7

#### Lecture Notes

A game that requires fast reactions should aim for 60 FPS. Performance describes whether or not our game meets our FPS goal, Optimization is the act of tidying up code/art to achieve better performance. 

Simple colliders are better for performance. Circle and square colliders are the most simple colliders to use! Use more complicated colliders sparingly, only when they're absolutely needed.

Build tests could be performed every week or every other week to check for good performance. Should be played on device, not in editor. 

### W8

#### Devlog Part 1

I'm assuming we'll get the character controller done, and get started on the physics objects. Alongside this, I'm also expecting we'll gather a bunch of our Sound Assets and chuck them in a google drive for easy use.

Here is our Trello board:
https://trello.com/b/O7MDRfw4/bad-employees-game-project-board

#### Devlog Part 2

https://github.com/vividbot/GDIM32-Final/commit/365e630a7967b703431c054c34e7320350525d2f 
My Commit!

I didn't get as much done as I would have liked. Sean got the character controller, but it was definitely a process and it was hard to get started without it, so I ended up focusing on grabbing some assets and attempting to help with bug fixes. My own edits to the repo were rather limited, but I did get started with the rat script, though it's pretty bare bones. This weekened, on Sunday, I'll pobably go in and finish it up so I still get a decent amount of work in before next class to make up for the relative lack of progress I made in class. I learned a good deal about github and working in a project with another person at the same time, it's not something I get to do super often so it was great building that skill!

### W9

#### Lecture notes

A good solution for an architectural problem is if it's easy to understand for someone else in the project. Leaving it approachable is ideal.

Making our lives easier isn't just good for other people in the project, it's also good for the actual rate of production! A well organized project is often a project faster and better made.
All of what we have talked about in class are design patterns that will help us write code that scales well.

#### Devlog 1

##### Part 1
Today in class I'm planning on finishing the Rat Movement script. I wasn't able to finish it, last week, but today I have a better plan on how to appraoch it, especially now that the Physics Object pick up script is working. 

##### Part 2
https://github.com/vividbot/GDIM32-Final/commit/282e4b21d034f191636577fb9527bf3c3ce3cdb9 My commit!
In this commit, I added the spline that lets the rats move. They move on a set track, and the idea is that the spline animator gets disabled when the player picks up the rat, allowing them to move them around.

Initally, my plan for this was to make the rats work with both the movement AND pick up, however I only got the movement working. It turned out the physics objects required a LOT of fine tuning with the raycast and general physics needs that I couldn't really work on the actual pick up mechanic without it. In the end I had to switch gears and continue working on the physics object script I made last week, and ended up getting it working properly through some trial and error. 

Sean and I worked together a lot over this class, as we needed to get our resective scripts working in tandem with each other. My Pick Up script was fighting with Sean's character controller/player setup, and vice versa. It was a lot of back and forth of pushes with small tweeks, talking about fixes, pushing again, and then tweeking again before we finally got our work connected and functional. It was a lot of fun, I learned a good deal about how to properly communicate with another team member about how to fix something or what bugs I was experiencing. 
On a side note, this was also my first time using both raycasts and splines. I've always avoided them because I was low key intimidated by them, but by using them in the final, I understand them so much better and they really aren't that hard to set up. It's just a lot of trial and error to get them working correctly. I'm super happy about that.

### W11

#### Devlog 1

##### Pre-playtest
Our goal on this playtest was overall game feel rather than testing specific task mechanics, as our game is pretty simple in that regard. I'm mostly looking for feedback/opinions on the physics pick up and what needs to change, as it's important to our game for that to feel good.
Our questions are:
Does the gameplay feel good? IE: Does the controller feel responsive, a good speed, etc.
Does the physics object pick up feel good/responsive?
Does the physics object pick up need anything, like tweeks or new mechanics to make it more enjoyable to use.

##### Post-playtest
The character controller speed was too fast.
The rotation on the physics objects felt weird, a little too spinny. Gotta find a way to slow that down a bit, maybe it correlates with the objects mass.

Notes outside of questions:

Knew to grab objects/which objects to grab
Objects can phase through walls/shelves sometimes
Took a while to actually do the stocking task
Knew to grab rats
Tried to block rats - might be fun to give the player the ability to block rats from moving. Maybe shoot out a raycast from the front of the rat and when it hits something it disables the spline animator?
UI was helpful
Need to find a way to clarify /which/ shelves need to be stocked, maybe through a shader or some UI?
Damien wanted to escape the confines of the Gas Station prison.

#### Devlog 2

##### Part 1

Today I'm going to work on NPC functionality, where they can speak to the player if they are within a certain distance and give them a task after a few lines of dialog. Alongside this, I've already added the ability to throw items.
If I have any time this evening, I'll continue working on the rat task.

##### Part 2

https://github.com/vividbot/GDIM32-Final/commit/ae81cd558533b14336149278cc63546430157eb5
Look at the ghost he is so happy

In this commit, it's kind of a culmination of the previous ones. I added NPC billboarding, interaction functionality, and the ability to throw objects, which were my goals for this lab. Once Sean is finished working on his respecive scripts with the tasks, I will go in and properly connect them later this week through events. 

NPC interaction was definitely my biggest task of the evening, and I will continue to work on it this next week so we have full NPC functionality ready for next class!

### W12

#### Lecture Notes

A rendering pipeline is a sequence of instructions for how everything in the game will be drawn to the screen (rendering)
Shaders made for a particular pipeline will only work in said pipeline. Be careful about assets you get online, as they might not be compatible with the rendering pipeline you're using.

#### Playtest Notes - Playtester was Logan

Question: Does object pick up feel good?

Logan didn't know how to interact with the NPCS, though he wanted to.
After a while, he assumed he couldn't interact with them at all.
Tried to walk on the rat lol
Ghost needs some kind of UI indicator
Also needs improvements on level design
Objects float awkwardly when pressed against a wall
rat pick up was super awkward
UI can update even when quest isn't active
Assumed you finished a quest by interacting with Ghost a 2nd time
Kept tryng to check in with ghost on progress on task
Didn't see the spawned quest boxes at all. 

#### Tasks for the day

Going to work on improving the level design and UI, that seemed to cause the most confusion during the playtest! Will be working on fixing some of the previously acknowledged bugs like the UI updating incorrectly. 

#### Tasks for the day reflection

https://github.com/vividbot/GDIM32-Final/commit/826c32ba267024e8bd38016b1e82f08de31cc58c
Implemented the new level design! Wanted to work on the UI, but Sean ended up working on UI and I didn't want to create any merge issues. So intead I worked on fixing some NPC issues (like the DialogBox not triggering correctly when there are multiple NPCS in the scene) and FINALLY got around to fixing the rat movement, which I have been meaning to do. 

The Level Design was definitely the biggest, so I liked the Commit that had that finished, but most of my other fixes were in the following commits!

### W12

#### Playtest notes
Still unclear where the quest is
Player controller sticky
Damien wanted to give items to ghost
Box sticking to air
Audio or visual inication task is finished
Damien suggested having multiple quest zones for one task

Damien liked that quests are simultaneous 
Box shouldn't be in one location
Wants more ghost interaction

#### Tasks for the day

My tasks today are a lot of view related things, such as shader work and lighting! A little script light, so I'm also working on some more bug fixing regarding the NPCS, as Damien found a bug with them where their dialog will overlap if you interrupt a different NPC.

#### Tasks for the day reflection

https://github.com/travislindenreid/GDIM32-Final/commit/232c76cea12a6bca931eed0a629d68f4add2dc9c

Finished the shaders and lighting, also fixed a couple bugs such as the dialog bug and some physics objects bugs. I then worked on some sprite work for the hands and  small variable tweaks. Linked my lighting push since I think it looks pretty in the scene...