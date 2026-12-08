# ai-evolution-2026

Foxes and Rabbits: Predator–Prey Population Model

1. Project Overview

This project uses the Lotka–Volterra predator–prey model to simulate how rabbit and fox populations change over time.

Rabbits are the prey, while foxes are the predators. When there are more rabbits, foxes have more food available, which can increase the fox population. As the number of foxes increases, more rabbits are eaten, causing the rabbit population to decrease. With fewer rabbits available, the fox population may then decrease as well.

The aim of this project is to explore these interactions using mathematics and computer programming.

2. Research Question

Can the Lotka–Volterra predator–prey equations predict changes in fox and rabbit populations over time, and how well does this mathematical model compare with a model trained on examples?

3. Mathematical Model

The project uses two differential equations:

dA = a * R - b * R * F
dB = c * R * F - d * F

Where:

(R) = rabbit population

(F) = fox population

(a) = natural rabbit growth rate

(b) = rate at which foxes catch and eat rabbits

(c) = rate at which eating rabbits contributes to fox population growth

(d) = natural fox death rate

(t) = time

These equations describe how each population affects the other.

4. Technologies Used

The project uses Python and the following libraries:

NumPy – for numerical calculations

Matplotlib – for plotting population graphs

SciPy – for solving the differential equations numerically

5. How the Program Works

Set the initial rabbit and fox population sizes.

Choose values for the model parameters.

Define the Lotka–Volterra equations in Python.

Use SciPy's numerical solver to calculate how the populations change over time.

Plot the rabbit and fox populations on a graph.

Analyse the results and observe the relationship between predators and prey.

6. How to Run the Project

Make sure Python is installed.

Install the required libraries using:

pip install numpy matplotlib scipy

Run the Python script:

python main.py

The program will display a graph showing how the rabbit and fox populations change over time.

Note: If your Python file has a different name, replace main.py with its filename.

7. Expected Results

The model is expected to show repeating changes in the two populations:

Rabbit numbers increase when there are relatively few foxes.

Fox numbers increase when there are enough rabbits to provide food.

Rabbit numbers decrease as the fox population grows.

Fox numbers eventually decrease when rabbits become scarce.

The cycle can then repeat.

The graph helps visualise the relationship between the two populations.

8. Model Limitations

The basic Lotka–Volterra model makes several simplifying assumptions:

There is enough food for rabbits.

Foxes mainly depend on rabbits for food.

The environment and model parameters remain constant.

The model does not account for weather, disease, migration or human activity.

The populations are treated as continuous values rather than individual animals.

Because of these assumptions, the model is a simplified representation of a real ecosystem.

9. Future Improvements

Possible improvements include:

Adding a limit to the rabbit population based on available food and habitat.

10. Checks
    
| Check | Result |
|---|---|
| New points | Biggest error 0.0966 at the checking points, 0.102 at 1,000 new points |
| Must always be true | Holds at 92.8% of 2,000 moments |
| 20% wrong-law test | The answer moves by 5.48; the model's own score did not warn us |

**What the law leaves out:** a limit on how many rabbits the land can feed, and other sources of food for the foxes.Including environmental factors such as seasons and weather.

Comparing the mathematical model with a model trained on simulated examples.

Testing how different starting populations affect the results.
