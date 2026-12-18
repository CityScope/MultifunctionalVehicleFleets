> [!WARNING]
> **Archived project.** CityScope no longer maintains this repository or provides security updates. The code and documentation are here for reference. Review the dependencies before running the code.
>
> [Explore other CityScope projects](https://github.com/CityScope)

Agent-Based Model developped at [CityScience](https://www.media.mit.edu/groups/city-science/overview/) using [Gama Platform](https://gama-platform.github.io/).

# Installation
  - Clone this repository
  - Download GAMA [here](https://gama-platform.github.io/download)
  - Run GAMA
  - Choose a new Workspace (this is a temporay folder used for computation)
  - Right click on User Models->Import->GAMA Project.. and import the project that you just cloned

# Overall Structure:
- The `main.gaml` file specifies the initialization state, as well as the different experiments to be run and a few global functions
- The `parameters.gaml` file specificies universal constants and simulation parameters
- The `Agents.gaml` file specifies simulation species and their behaviors.
- The `Loggers.gaml` file generates the output files

Some basic functions are based on our previous work [FoodDeliveries](https://github.com/CityScope/FoodDeliveries)
