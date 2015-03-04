#Welcome to the helloWorldGeneticAlgorithm wiki!
The helloWorldGeneticAlgorithm is an efficient and vectorized Genetic Algorithm that finds ideal strings from random ASCII characters.

## Introduction
The helloWorldGeneticAlgorithm Wiki is a place for me to document how to implement a genetic algorithm in Matlab that will evolve strings into the desired target string. 

This site will be broken up into the following different parts:
* Optimization Problems - Why Use Heuristic Solutions?
* Evolutionary Programming and an Intro to the Genetic Algorithm
* The Parts of a Genetic Algorithm
* Parallel Genetic Algorithm Design
* Full Implementations of Genetic Algorithms

## Optimization Problems - Why Use Heuristic Solutions?
Optimization problems are a common occurrence in the real world and a major part of computer science is dedicated to solving optimization problems. So what exactly is an optimization problem? At its core an optimization problem can be thought of as a math function or a for those of you who are less mathematically inclined, a puzzle. The hard part of these optimization problems is finding which solution to your function or your puzzle is the ideal solution. That is to say there may be many answers that are valid solutions to your math function, or there may be many different ways of solving a puzzle, but there may be a best (or at least a relatively best) way to solve the function or puzzle. You will find that there are many different types of optimization problems and there are even more ways to solve an optimization problem.

### Different Types of Optimization Problems
There are a number of different ways to define an optimization problem, but one way is to break them down into either a continuous problem or a combinatorial problem. Continuous problems are defined by their use of continuous variables instead of the discrete variables a combinatorial problem would use.

##### Continuous Optimization Problems
Continuous optimization problems are problems that allow for the variables to consist of any values within a certain data set. Most commonly variables are allowed to consist of the real numbers (which consist of zero, the natural numbers, fractions, and non-repeating decimals).

An example continuous optimization problem would be a manufacturing company attempting to maximize their profits by changing different variables in the manufacturing process. The company might try making more or less of one type of product, change the way they build products, try new materials, etc. 

##### Combinatorial Optimization Problem
Combinatorial optimization problems differ in that each variable is a discrete type of data. Variables are represented as integers, graph lines, or even a permutation.

Some famous examples are the Traveling Salesman Problem, the Knapsack Problem, and Minimum Spanning Tree Problems.
The Traveling Salesman Problem consists of a number of cities with the goal being to find the shortest that allows the 'salesman' to visit each city 1 time and only 1 time.

### Why Use a Heuristic Solution?
Heuristic solutions are solution techniques that are not necessarily optimal, but are close enough to optimal for the task at hand. For example if you wanted to find the absolute best path through a Traveling Salesman Problem  with 80,000 cities you would have to test every possible combination of each city; however, if you were willing to accept a solution that may be very close to the ideal solution (or may actually be the ideal solution) then you could implement a heuristic algorithm to solve the Traveling Salesman Problem and find a (relatively) optimal solution in a fraction of the time.

The Genetic Algorithm is a type of heuristic algorithm.