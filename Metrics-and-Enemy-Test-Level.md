In order to ensure that player movement throughout my level feels smooth and consistent, I created a test map in Trenchbroom to determine some metrics for the final map. These include things like the height, width, and length of hallways and rooms, as well as player-centric metrics like their furthest jump distance or how high and wide cover needs to be. I also did some testing to familiarize myself with the enemies that I'll be using throughout my level, noting things like their optimal attack range and what environments allow for the best interactions.

## Metrics
One of the most basic, but most important, parts of designing a level is understanding how the player will move around within it. I tested within Trenchbroom to determine the following metrics, all measured using Quake units:
* **The height of a standard jump up:** 40 units
* **The distance of a standard jump forward:** 128 units OR 160 units (both distances feel natural and easy)
* **The distance of a _difficult_ jump forward:** 224 units is the maximum distance
* **The height of the steps up a staircase:** a step up of 8 units feels smooth, but the stairs are too flat - 12 units is also fairly smooth and provides a steeper staircase.
* **The steepest angle/incline that should be used for ramps:** I found that a ramp that is 128 units long and 64 units high at its peak provides enough of an incline without seeming too steep. This map also won't feature many, if any, ramps.

INSERT IMAGE OF TESTING AREA HERE

* **The height and width of standard full cover:** 64 units (but objects used for cover will vary in dimensions)
* **Cover height variations:** 40 units can be shot _and_ jumped over; 72 units can be seen and shot over if jumping, but not jumped/shot over from the ground

INSERT IMAGE OF COVER HERE

In addition to measuring how players will naturally be moving around the level, I needed to make sure I had an understanding of how to scale the rooms and hallways. The following metrics are what I settled on:
* Width of a standard hallway: 256 units in the sections that take place in the bunker, 128 units in the sections that take place in the past
* Narrowest path/hallway (for both settings): 64 units wide - pathways this narrow would feature no enemies and likely only be used for secrets
* Height and width of standard doorways: 96x96 units for the bunker, 80x80 units for the past
* Ceiling height in a standard hallway/room:
* Ceiling height in a confined hallway/room:
* Length of a long hallway:
* Length of a short hallway:
* Dimensions of a large room:
* Dimensions of a small room: