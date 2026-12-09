# Task 3: Responsibilities

## Class analysis

| Class | Responsibilities | Reasons to change |
|---|---|---|
| `Car` | Stores car state and controls speed, movement, turning, and boundary checking. | Speed rules, movement rules, or boundary-collision rules change. |
| `Movable` | Defines the methods of a moving object: `move()`, `turnLeft()`, and `turnRight()`. | The required movement operations change. |
| `Volvo240` & `Saab95` | Represent a Volvo or Saab and decide how fast they accelerate; `Saab95` also handles turbo. | Engine power, trim factor, colour, acceleration formula, or turbo behaviour changes. |
| `CarController` | Connects buttons to car actions, runs the timer, stores the cars, triggers movement and boundary checks, and updates the drawing panel. | New buttons, a different timer speed, a new car type, a change in how cars are drawn, or a change in panel size. |
| `CarView` | Creates and shows the window, buttons, and gas spinner, and owns the draw panel. | Window layout, button names, or button positions change. |
| `DrawPanel` | Loads car images, stores a position for each car, and draws them. | Car images, image paths, drawing style, or the number of cars changes. |
| `CarApplication` | Creates the cars, controller, and view, and connects them. | The initial setup or start positions change. |

## SoC and SRP analysis

| Class | SoC | SRP |
|---|---|---|
| `Car` | Mostly good: car behaviour is separate from the GUI, but `checkBounds()` mixes vehicle behaviour with screen-boundary rules. | Mostly yes, but the boundary rule could be moved out. |
| `Movable` | Good: it only defines movement. | Yes. |
| `Volvo240` & `Saab95` | Good: each type has its own acceleration behaviour. | Yes. |
| `CarController` | Weak: it mixes user input, timer updates, storing cars, boundary checking, and drawing logic. | No: it has several reasons to change. |
| `CarView` | Good: it handles the user interface. | Mostly yes. It also owns the draw panel and defines size constants that the controller uses. |
| `DrawPanel` | Mostly good: it only handles drawing, but it is hard-coded to exactly one Volvo and one Saab, and it keeps its own copy of each car's position. | Mostly yes, but it is not general. |
| `CarApplication` | Good: it only wires the objects together. | Yes. |

## Classes that should be split

`CarController` should be split because it handles several different concerns:

- User input from buttons.
- Timer updates.
- Storing and updating the cars.
- Boundary checking.
- Deciding which drawing method to call for each car type.

The car storing, updating, and boundary logic should move into a separate model class. The controller should only handle input and the timer. `DrawPanel` should read the cars from the model and draw them.

`Car.checkBounds()` should also be moved out of `Car`, because the size of the world is not a property of a single car.

## Classes that should be fused

No classes need to be fused. However, the car position is stored twice, once in `Car` and once in `DrawPanel`. This duplicated state should be removed so that `DrawPanel` reads positions directly from the cars.
