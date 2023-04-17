# Advanced Tools Assignment 
Rommert Straatsma
517909, ECM2V.Ea

## Introduction
This project focuses on Artificial Intelligence and how it behaves when given different situations. I expand on the unity project "SmartBoats" originally created by Yvens Rebouças Serpa. The original build has boxes, boats; which can get points form collecting the boxes, and prirates; which can get points form collecting both boats and boxes. Each boat and pirate that has the highest amount of points by the end of a certain period of time will have their values carried over, and potentially mutated, over to the next generation. This way, ideally, each agent will optimize their behaviour after multiple of these sessions.

## Implementation
Firstly, during this assignment I will add another agent who competes with both already existing agents and see to what extent the new agent makes a difference.
For the sake of convenience, I will refer to each agent as follows for the rest of this project:
* Plants -> Boxes.
* Herbivores -> Boats.
* Carnivores -> Pirates.
* Omnivores -> New agent.

The function for the plants and herbivores will remain unchanged. However, The new agent, the omnivore, will be able to get points from both plants and herbivores. The Carnivores will now be able to also get points from the omnivore.

Apart from the new agent and minor changes to how each agent can collect points, mechanics such as carrying over and mutating the genes in the new generation stays the same and is now also applicable to the omnivore.

Secondly, I will add a class that derives from the generation manager that includes the modulation of population density, the "populationManager". In this class I asjust a few methods sothat after each generation, the manager checks how many of each agent type is left, takes that into it's calculations. This will change the amount of that agent in the next generation. Agents that get no points will reduce the population amout while agents that perform exceptionally will increase their population amount. The population's size will not go below the parents amount. This way the system does not get permanently "damanged". but still all offsprings will get the genes (variables) from the best performing boat.

As a baseline, I will note the most relevant statistics that the base itteration starts with:
Proportion:
* Plants: 150.
* Herbivores: 30.
* Carnivores: 15.
* Omnivores: 15.

Danger Rate:
* Herbivores: 
> Plants: +2
> Carnivores and omnivores: -100
* Carnivores:
> Plants: +0.1
> Herbivores: +3
> Omnivores: +5
* Omnivores: 
> Plants: +0.5
> Herbivores: +5
> Carnivores: -100
Generation time: 20s
Mutation odds: 40%
Mutation factor: 3

## Results
