# Vocabulary

* Adapter - 
* AMQP protocol - message broker protocol.
* Anonymous function - lambda function
  * Aka Closure(Bal17,p94)
* Cases
  * camelCase
  * kebab-case
  * PascalCase
  * SCREAMING_SNAKE_CASE
  * snake_case
* Composable - 
* declaration - XXX
* elision - XXX
* expression-oriented language - XXX
* Higher order functions - The function again is an example of a higher order function, which is a function that takes another function (or more than one) as parameter(Bal17,p93).
* idempotent - a property of some operations such that no matter how many times you execute them, you achieve the same result. (https://www.techtarget.com/whatis/definition/idempotence)
* IDL - Interface Definition Language.
* Mocking - emulates responses for requests
* polyglot - knowing or using several languages.
* polymorphics - When a function can acecpt arguments of different type(Bal17,p123)
* promise - represents a delayed result that will be available later. See also Reactors(Kol19,p95)
* Reactors - A reactor allows a developer to run multiple activities in the same thread. A reactor keeps a set of promises and continues to poll until it is completed and the result is returned. see also promises(Kol19,p95)
* Stack - XXX[what-and-where-are-the-stack-and-heap](https://stackoverflow.com/questions/79923/what-and-where-are-the-stack-and-heap)
  * the stack has a limited size, the size of the heap can grow as much as the space needed(Bal17,p55).
* Statement - XXX
* TDD - Test-Driven Development.
  * is suitable for projects that have a good specification, because if you haven't decided on the solution, you will have to rewrite tests multiple times. In other words, TDD is not suitable for projects in which bugs are not critical, but where high-speed development is required(kol18,p330).

#### Karnaugh map

* [Introduction to Karnaugh Maps - Combinational Logic Circuits, Functions, & Truth Tables](https://www.youtube.com/watch?v=RO5alU6PpSU)
* [Karnaugh map](https://en.wikipedia.org/wiki/Karnaugh_map)

## Mathematics in games

### Mechanic

#### 2-D Rotational energy

* [How to Calculate Torque](https://www.wikihow.com/Calculate-Torque)
* [Torque wiki](https://en.wikipedia.org/wiki/Torque)
* [PHYSICS OF BOUNCE](http://www.physics.usyd.edu.au/~cross/BOUNCE.htm)
* [Rotational energy](http://labman.phys.utk.edu/phys135core/modules/m8/energy.html)
* [finding angular velocity and regular velocity when bouncing off a surface with friction](https://physics.stackexchange.com/questions/11686/finding-angular-velocity-and-regular-velocity-when-bouncing-off-a-surface-with-f)

* rotation speed -
* torque - [Torque definition](https://en.wikipedia.org/wiki/Torque)
* force - [Newton meter](https://en.wikipedia.org/wiki/Newton_(unit))
* velocity - 

* When the ball hits a surface I assume that the ball rotation will change the balls movement velocity.

* F = M * A
  * F - Force (N = 1 kg*m/s^2)
  * M - Mass (g)
  * A - Acceleration (m/s^2)
* T = F * r
  * T - Torque (N * m)
  * F - Force
  * r - radius
* I = 1/2 * M * r^2
  * I - Moment of inertia
  * M - Mass
  * r - radius
* angular acceleration = 
  * angular acceleration - radians/s^2
* T = I * AngAcc
  * T - Torgue (N * m)
  * I - Moment of inertia (kg * m^2)
  * AngAcc - rad/s^2
* Rotational kinetic energy = 1/2 * I * w^2
  * I - Moment of inertia
  * w - angular speed

* TODO make the ball bouncy?

I'm guessing it will attemp equilibrium, so that the Ekin of the liniar movement and the rotational kinetic energy will be the same (hmm I guess if the two energies are oposed)
 well if the rotation and the linear are the same then the energy is preserved???
