# Advanced Tools Assignment 
Rommert Straatsma
517909, ECM2V.Ea

## Introduction
This project focuses on Artificial Intelligence and how it behaves when given different situations. I expand on the unity project "SmartBoats" originally created by Yvens Rebouças Serpa. The original build has boxes, boats; which can get points form collecting the boxes, and prirates; which can get points form collecting both boats and boxes. Each boat and pirate that has the highest amount of points by the end of a certain period of time will have their values carried over, and potentially mutated, over to the next generation. This way, ideally, each agent will optimize their behaviour after multiple of these sessions.

## Implementation
During this assignment I will add another agent who competes with both already existing agents and see to what extent the new agent makes a difference.
For the sake of convenience, I will refer to each agent as follows for the rest of this project:
Plants -> Originally astablised boxes.
Herbivores -> Boats.
Omnivores -> New agent that will be able to get points from both herbivores and plants.
Carnivores -> Pirates, now also able to get points form the new Herbivore agent.