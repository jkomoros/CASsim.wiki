# Basic Design

Simulations consist of input parameters, which are fed to a simulation function that then splits out an array of runs. Each run is one run of the simulation, and consists of one or more frames. Frames are the individually renderable frames that might plausibly be output in an animation.

A simulation has a few things it does:
- A generator function which takes the options object and produces a set of runs
- A renderer, which is provided a frame and renders it into the DOM
- A run scorer, which given a run returns the final 'score' of that run, an array of numbers between 0.0 and 1.0 (the length of the array is specific to the simulation)
- A frame scorer, which given a frame returns the intermediate 'score' of that frame (for graphing over time)
- A success scorer, which takes a run score and decides if it should be considered success or not


