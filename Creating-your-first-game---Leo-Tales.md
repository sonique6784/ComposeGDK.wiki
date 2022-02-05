# Creating your first game

Welcome to this first tutorial on How to create your first Game. We are going to create a simple runner game.

## What is a Runner game?
A more modern variant of platform games (generally 3D scrolling), called "runners", have the main character always moving forward at high speed while the player must direct it properly to not make it fall or crash against obstacles, and manage to reach checkpoints on time. Due to the relative simplicity of the controls, this kind of games is best suited for mobile devices, and has become very popular in recent years. source: [wikipedia](https://en.wikipedia.org/wiki/Platform_game)

## Game design
Any game needs some rules and design, this is what will make the game unique.

### Character
We will have a character, his name is Leo. Leo is a young lion, he arrived in a city after jumping on a boat a few months ago.

Our character will move horizontally (or at least the decor will move, making the gamer feel like the character is moving forward). The character will look toward the right of the screen and will always be in the center of the screen.

### Environment
Leo will evolve in an urban environment that he is not familiar with. He will have to avoid danger and keep surviving by eating and drinking.


### Gameplay
The speed of Leo will increase with time. It will increase after every miles stone, a milestone occurs every 15 seconds.

While progressing Leo must do 2 things to continue surviving:

 * avoid obstacles (this is typical of any runner games)
 * collect food items (because running is tiring)


Leo can survive 1 milestone without eating
Leo will die if he hits any obstacle (I know it is tragic)
They will be 15 milestones which make the maximum game time of 3min 45seconds

### Display
The screen will show how how much energy Leo has collected, this number will decrease every 15 seconds, has Leo will consume
The screen will also show which milestone we are at start at 1
Leo will start the game with 1 food item (which will be consumed when he reach the first milestone

### Controls
Leo will be able to jump using the UP arrow key on Desktop and by taping the screen on touch screens.

This will help Leo to collect food items and to avoid obstacles.

The jumping distance is 3 times the height of our character

### Obstacles and food items
Both Obstacles and food items will be either on the floor or anywhere within jumping distance.


### Extra screens
In order to make the game a full-product, we will have a intro screen, showing graphics and a start button
When the player die we will show a Game Over screen
Finally if the player manager to avoid all obstacles and feed Leo regularly, a Win screen will be show to congratulate the player and a play again button



## Foundation of the Game
### Before we start
I recommend to code on a Mac with IntelliJ Community and to run the Game on your Mac Desktop. it allows quick compilation and a faster iteration in the development

### Setup the project
Start by cloning this repository:
`git@github.com:sonique6784/ComposeGDK.git`

The follow the `README` instructions in order to get everything setup.

Note: I'm working on making ComposeGDK a actual library that you can include in a new project, stay tuned.

## Step 1 - Directory structure
Head to `common/src/commonMain/kotlin/me/sonique/common/`

Create a folder `leotales`

Inside, create 2 folders, `ui` and `game`

The `ui` folder with host all Compose files while `game` will be home of the logic and game mechanisms


In `ui` folder we are going to create an empty file named `Game.kt` (just a file not a class)

In `game` folder we are need to create a class named `LeoTales` (which result in LeoTales.kt)

## Step 2 - Outlining our Game
The Game Canvas is your game surface, this is where you will display the character, the decor, the score and energy counter.

We will separate our UI from our Data, let's start with the UI.

Head to the `ui` folder and open `Game.kt` we created earlier.

We will roughtly create our Game screen, this will be done with **Compose**.

```
|--------------------------------------------|
| LeoTales          Lvl: 3            E: 2   |
|--------------------------------------------|
|                                            |
|          _^\_                              |
|         (____)                             |
|                                            |
|                                            |
|                                            |
|                                            |
|                                            |
|                                            |
|                    🦁        ___     🍎    |
|______________________________|__|__________|
```


Let's start from the top and move our way down.


### StatusBar
The Status bar is has 3 pieces of text on a Row. It sits at the top of the screen with will also contains the actual Game Canvas.

```
@Composable
@ExperimentalComposeUiApi
fun Game() {

    Column(modifier = Modifier.fillMaxHeight()) {
        Row(modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween) {
            Text("LeoTales", modifier = Modifier.padding(8.dp))
            Text(
                "Level:  3",
                modifier = Modifier.padding(8.dp)
            )
            Text("Energy: 3", modifier = Modifier.padding(8.dp))
        }
    }
}
```


### Game Canvas 
Now we can add our empty Game Canvas, this is provided by ComposeGDK

```
    Column(modifier = Modifier.fillMaxHeight()) {
        } // end of Row
        ...
        GameCanvas { 
            
        }
    } // end column
```

### Game Engine
We are going to look at the game structure and what key objects we need.

We have a few data to represent:

 * Current level
 * Energy level
 * Leo and it's position
 * Obstacles and their positions
 * Food items and their positions

#### Creating the data object
Head to `leotales/game` and open the class LeoTales.

Compose GDK requires you to extend `CGDKGame`

```
class LeoTales : CGDKGame() { ... }
```

#### Building the status bar
they are 3 information to show in the status bar"

 * Game title
 * Current level
 * Energy level

We are using mutableStates so that we can update the UI easily in Compose:

```
class LeoTales : CGDKGame() {
    val gameTitle = mutableStateOf("Leo Tales")
    val level = mutableStateOf(1)
    val energy = mutableStateOf(1)
```

We need to link this to the UI, so let's head to our composable `ui/Game.kt` and we are using `remember` with the class our game class name `LeoTales`

```
fun Game() {

    val game = remember { LeoTales() }
```

Below we can modify our `Text` to use the states coming from the `LeoTales`

```
Text(game.gameTitle.value,  ...)
Text("Level:  ${game.level.value}", ...)
Text("Energy: ${game.energy.value}", ...)
```

When you run the game again, you will see the score as you have set it for the `val level and energy`


## Step 3 - Positioning Game Objects on the GameCanvas

### Creating our first Game Object aka CGDKObject
A game object is something a shows on the Game Canvas. We are going to start with Leo.

Leo will be represented by a lion image, and the GDK provides `ImageCGDKObject` to help you render the image on the canvas.

Go ahead and download the image below and move it in `./common/src/commonMain/resources/`

![](https://github.com/sonique6784/ComposeGDK/raw/documentation/leotales-tutorial/common/src/commonMain/resources/leo.png)


We are going to create a class for Leo, create a new class in `leotales/game`

```
class Leo: ImageCGDKObject("leo.png") 
```

This will later be useful to implement other things Leo can do.

It's now time to add Leo to the Game, head to `game/LeoTales.kt`

```
class LeoTales : CGDKGame() {
   ...
   val leo = Leo()
```

### Positioning Leo, the Game Object
Leo will be standing in the center of the screen and at the bottom.

Compose GDK provides some helpers to place GameObjects.

We will need to use `Placement` class. Head to `LeoTales` again and add the `init` section.

Then we are going to set the coordinates where Leo should stand. 

   1. In order to calculate that, we also need to define the Game window size, for this exemple 480x320.
   2. We initialise Placement helper
   3. we use Placement to set the coordinate for us
 


```
val WINDOW_SIZE = IntSize(480, 320) // 1

class LeoTales : CGDKGame() {
   ...
   val placementHelper = Placement(WINDOW_SIZE) // 2
   init {
   		leo.mutablePosition.value = placementHelper.toBottomCenter(leo) // 3
   		this.addGObject(leo)
   }
```

### Rendering
Leo's data is now all set and we need to allow our UI to read the data and render it.

Head to `ui/Game.kt`, here we are goign to add our render for our `LeoTales`. Note that render can be extended when you add your own game object.


```
    ...
    GameCanvas {
	    game.render()
	 }
```

### Running the game
Let's see how Leo looks like on our screen!

```
$ ./gradlew run
```

![](https://github.com/sonique6784/ComposeGDK/raw/documentation/leotales-tutorial/.github/assets/documentation/step3.png)

## Step 4 - Adding one obstacle and food item (exercise)
By leveraging what we just learned: using GameObject and positionning GameObject, we can repeat the same process to create one **obstacle** and one **food** item.

#### Resources
Here are an image for obstacle and another one for food

![](https://github.com/sonique6784/ComposeGDK/raw/documentation/leotales-tutorial/common/src/commonMain/resources/obstacle.png)

![](https://github.com/sonique6784/ComposeGDK/raw/documentation/leotales-tutorial/common/src/commonMain/resources/food.png)



#### Tips
Start with creating a GameObject just like `Leo` for each kind of items. Then setup your GameObject on the canvas by setting the position and size. You can leverage other function of the `Placement` class as well as some extension function `leftShift`, `rightShift` they can be found in `Vector2Extension.kt`

You can see the solution [here](https://github.com/sonique6784/ComposeGDK/commit/065847658741467efa2c081c260279e366e9b5f6)

The result should look something like this: 

![](https://github.com/sonique6784/ComposeGDK/raw/documentation/leotales-tutorial/.github/assets/documentation/step4.png)

## Step 5 - Background and Animation of the scene

### Adding the background decor
I've prepared this background for you that you can use.
similarly to the previous task, we are going to add our background decor using another Game Object.

![](https://github.com/sonique6784/ComposeGDK/raw/documentation/leotales-tutorial/common/src/commonMain/resources/decor.png)

```
class Decor: ImageCGDKObject("decor.png", size=Vector2(480.0, 260.0), isTexture=true)
```

This time we are setting `isTexture` to true, which mean the decor can repeat itself if the container is larger, which will be useful later.

You should have something looking like this:

![](https://github.com/sonique6784/ComposeGDK/raw/documentation/leotales-tutorial/.github/assets/documentation/step5.png)

#### Adjusting some objects
Leo, the obstacle and the food looks a bit too low, let's move them up slightly. Once again we can use `Placement` to move them up.

Head to `LeoTales.kt`
```
import higher
...
placementHelper.toBottomCenter(leo).higher(10)
toBottomCenter(food).rightShift(170).higher(10)
```

We have all the key elements of our game, we can start animating. 
we are going to start with the background.

### HorizontalScroll
Compose GDK, provide `HorizontalScroll` and `HorizontalAutoScroll`, we are going to use the second one that can help moving the background decor automatically.

head to `LeoTales.kt` and let's declare `HorizontalAutoScroll`, and set  slow speed for now.


```
private val horizontalAutoScroll = HorizontalAutoScroll(speed = 2)

```

We also need to tell what objects need to move, and the only thing to do is to add them to `horizontalAutoScroll`

```
horizontalAutoScroll.addObject(decor)
```

Since we want everything to move but Leo, let's also add our obstacle and our food object

```
horizontalAutoScroll.addObject(food)
horizontalAutoScroll.addObject(obstacle)
```

If you run the game, you should see thing animating and the effect that Leo is progressing in the environment.

## Step 6 - Collisions
We are going to use collision to know when Leo get into an obstacle or grab some food.

The `CollisionHelper.detectCollision` get a Game Object and a list of objec, then detect if they get into each others. Hence we are going to create 2 list of GameObject, one for Food items and one for Obstacles.

For now we have only one obstacle and one food item.

```
class LeoTales : CGDKGame() {
   ...
   private val obstacles = mutableListOf(obstacle)
   private val foods = mutableListOf(food)
```

In the `update()` function, we are going to call CollisionHelper to calculate the collision at every frame.

```
// Check if Leo enter in collision with an Obstacle
val obstaclesCollisions = CollisionHelper.detectCollision(leo, this.obstacles)
// Check if Leo enter in collision with some Food
val foodCollisions = CollisionHelper.detectCollision(leo, this.foods)
```

Finally, we need to implement our business logic when a collision happen.

When Leo inconter an obstacle, we need to decrease his energy by 1.

```
this.energy.value = this.energy.value - 1
```


When Leo encounter a food item, we need to increase his energy by 1 and make the food item disapear

```
this.energy.value = this.energy.value + 1

// remove from the scene
this.gameObjects.remove(foodItem)
this.foods.remove(foodItem)
```


## Step 7 - Game Controller
It is time to let the player avoid the obstacles. We are going to add a Game Controller, so that Leo can jump above the obstacles.

Compose Game Development Kit provides a few game controllers and we are going to use the `DirectionGameController`. It offers 4 directions (up, down, left, right). We will use only the Up key to make Leo jump.


### Adding the Game Controller
So let's head to `LeoTales.kt` and create our directional controller and add it to the controller of the game.

```
val directionGameController = DirectionGameController(
            upCallback = {
                //TODO: Add jump here
            })
            
this.gameControllers.add(directionGameController)
```

### Handling the key press
In the previous step, we add the game controller and declared the upCallback. This will be called whenever the Up key is pressed.

Now we need to action, in our case we have only one game object that needs to react to Up, it is Leo.

We are going to create a dummy Jump function for Leo, so that we can call it in the call back.

```
class Leo: ImageCGDKObject(...) {
    fun jump() {
        
    }
}
```

In our callback, we are going to call `jump()`
```
upCallback = {
    leo.jump()
}
```

and finally, we need to fill up the `jump()` function so that our Leo can jump. We can use the `AnimationHelper`. The distance we jump, must be higher than the height of the obstacle, which is `50`.

```
fun jump() {
	AnimationHelper.jump(listOf(this), distance = 75, AnimationHelper.SPEED_NORMAL)
}
```

### Wiring with UI
The key events are coming through the UI (Compose), so we need to link our `ui/Game.kt` with `game/LeoTales.kt`. 

`GameCanvas` is takes one argument for game controllers `keyboardHandler`. This need to be provided by `LeoTales` by implementing the `ProvideDirectionalController`

Let's start with that and head to `LeoTales.kt`

```
class LeoTales : CGDKGame(), ProvideDirectionalController {

...
    override fun getDirectionalController(): IDirectionGameController {
        return this.gameControllers.first { it is IDirectionGameController } as IDirectionGameController
    }
```

So now in `ui/Game`, we can set the `keyboardHandler`:

```
GameCanvas(
    keyboardHandler = KeyboardDirectionControllerHelper(game.getDirectionalController())
)
```

### Tweaking the values
Leo can jump but we need to adjust the values in order to get the game playable.

We can start with calculating the minimum speed given the size of an obstacle and the parameters of the jump.

Lets set jump to 120, which mean the Leo is going to travel at 120px per seconds. 

Given while Leo is in the air, the obstacle need to pass below, we need the speed to be at least 120.



We first going to increase the speed for `horizontalAutoScroll` to `130`, that will make the decor, food and obstacle move faster.

We need to adjust Leo' size, given the obstacle is `25` large, our hero should get closer to this size.

```
class Leo: ImageCGDKObject("leo.png", size=Vector2(25.0, 17.0)) {
```


