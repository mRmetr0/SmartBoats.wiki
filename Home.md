# Advanced Tools Assignment 
Rommert Straatsma
517909, ECM2V.Ea

## Introduction
This project focuses on Artificial Intelligence and how it behaves when given different situations. I expand on the unity project "SmartBoats" originally created by Yvens Rebouças Serpa. The original build has boxes, boats; which can get points form collecting the boxes, and pirates; which can also get points from collecting boats. Each boat and pirate that has the highest amount of points by the end of a certain period of time will have their values carried over, and potentially mutated, to the next generation. This way, ideally, each agent will optimize their behaviour after multiple generations.

## Justification
I find the concept of Artificial Intelligence and what it can be used for fascinating. I find it interesting that such tools can be used to analyse domains such as nature from a hypothetical perspective. Having to change the slightest variable to get a completely different outcome from the same simulation. I'm curious to see if I can recreate something similar using the AI build that I was given and modify it in such a way that it somewhat resembles an evolving ecosystem where not only the behaviour of the agents change and evolve, but also the population density. I'm curious to see if I can simulate an ecosystem in which population density of one agent can influence another.

## Implementation
Firstly, during this assignment I will add another agent who competes with both already existing agents and see to what extent the new agent makes a difference.
For the sake of convenience, I will refer to each agent as follows for the rest of this project:
* Plants -> Boxes.
* Herbivores -> Boats.
* Carnivores -> Pirates.
* Omnivores -> New agent.

The function for the plants and herbivores will remain unchanged. However, the new agent, the omnivore, will be able to get points from both plants and herbivores. The Carnivores will now be able to also get points from the omnivore.

Apart from the new agent and minor changes to how each agent can collect points, mechanics such as carrying over and mutating the genes in the new generation stays the same and is now also applicable to the omnivore.

Secondly, I will add a class that derives from the generation manager that includes the modulation of population density in between generations, the "PopulationManager". So if one population performs really well once, their population will grow in the next generation. On the opposite, if a population does not perform well, their next generation will shrink in size. 
The manager can be modified to tweak the population growth of each agent. The most important modifiers are:
* Minimal survival threshold: Each agent needs to have this amount of points to survive. If they do not meet this threshold, they lower the population amount.
* Minimal offspring: Each newly generated population can not go below this number in size. This is to prevent any population from going "extinct" and permanently damaging the system.
* Apex threshold: Agents that preform really well will have more points. The population will grow for each time that this agent's points exceeds this threshold.
* Consistent population growth: No matter how the population performs, it's size will always grow with at least this variable.

## Results first tests
## Base Test
Starting with the base test run in which minimal changes were made to the manager's variables. The growth of each population is severely dependant on the performance of the agents themselves. The threshold to survive is high and the threshold to increase population is higher. Mutation odds are 25% and the mutation factor is large. I recorded 100 generations that each take 15 seconds. I will keep the amount of plants throughout this testing consistnetly at 175. 
![afbeelding](https://user-images.githubusercontent.com/99254814/233395813-1671b2aa-aa2e-41f0-8021-5bf45735bcc8.png)
### Analysis
There is a vague correlation between the populations in this graph. The growth of the herbivores would lead to the growth of the omnivores, which would lead to the growth of the carnivores, according to the spikes in the graph. The issue here is that both the omnivores and carnivores population do not grow much and mainly stick around their minimum population size throughout the entire simulation. This is because their apex threshold is too high, so only when their major supply for points (omnivores->herbivores, carnivores->omnivores) is in large quantities, do they gather enough points to make the population grow. But because the amount of those suppliers is smaller in the next generation, it is harder for the other populations to maintain their size because of the high minimal survival threshold. So their populations rarely leave the ground for long.

## Lower Apex threshold
For the next test I decrease the apex population threshold for all populations and see if that allows them to grow more. I also increased the base population growth in the hopes that it will help all populations to at least grow for a more considerate amount of generations. 
![afbeelding](https://user-images.githubusercontent.com/99254814/233404223-a113f9fe-b102-4c4c-9d67-3c9f860910c2.png)
### Analysis
It turns out that, in this iteration, it is harder for the herbivores to manage a large population at all. But the omnivores and carnivores do get spikes in population sizes. The spike in size of both the carnivores and herbivores are large at the start because the herbivores start with a large population but quickly reduce to their minimum population size, due to the success of the carnivore and omnivore. The carnivores can stay above their minimum size because the apex threshold is reduced, therefore it is easier for them to grow in population, alongside having a higher consistent growth modifier. And since they grow in size, they keep reducing the other populations to below their minimum size. Which is why they remain at the bottom throughout most of the simulation.

## Results second tests
## Custom consistent population growth
I found in the previous tests that one consistent growth variable for all to be inaccurate and split the variable into 3, one for each population. I put the herbivores rather high (5), and the carnivores and omnivores and a lower value (2).
![afbeelding](https://user-images.githubusercontent.com/99254814/233409429-58809e0d-4135-4d66-b0d3-dd5f64be4389.png)
### Analysis
This graph shows the correlation between each population more clearly then earlier tests. The herbivores grow due to the lack of predators at that time, the omnivores grow after the herbivores do because the herbivores give them the most amount of points, and their quantity increases. The carnivores grow because the omnivores give them the most amount of points and they increase in size. The herbivores decrease in size because their masses grow the omnivores population, which will then outnumber the herbivores. The omnivores shrink in size because the herbivores shrink, and because their masses make the carnivores grow in size. Lastly, the carnivores shrink after a while because their greater size decreases the omnivore population, thus decreasing their major source of points.

## Larger herbivore growth
Looking at the last test, I find the spikes and overall population size of the herbivores to be rather low and aim to have their sizes match a little more with that of the rest of the populations. So I increased the herbivore's consistent population growth. This gave the following result:
![afbeelding](https://user-images.githubusercontent.com/99254814/233414996-b15bdbb5-4836-4eaf-8b60-03b55c3d672b.png)
### Analysis
The graph shows that the lower point of the herbivore's population has risen since the last test. The graph looks more lively with all populations having higher and shorter spikes, apart from the herbivores, with longer, shorter spikes. The predator's spikes are larger because the overall growth of the herbivores are larger, so decreasing their population is a slower process, thus giving them more points over the spike's generations. But the spikes lower just as fast because at the top of the spikes, the predators are at their biggest in size and the herbivores in their smallest, thus making it difficult to acquire enough points to grow or survive at that point.

## Conclusion
A genetic algorithm such as this one can not accurately convey the entire process of an ecosystem as accurate as what occurs in real life. But it is capable to recreate something more simple with agents evolving to acquire the most amount of points with the circumstances that they are given. I think that the simulation can give results that are similar to that of an actual ecosystem, regarding population density specifically and how one population's size can effect another population's size.
