# Degrees of Separation

This project implements a program that determines how many "degrees of separation" apart two actors are, based on the Six Degrees of Kevin Bacon concept.

## Overview

The program finds the shortest path between any two actors by choosing a sequence of movies that connects them. The search algorithm is implemented using Breadth-First Search (BFS) to guarantee finding the shortest path of connections.

## Course Project

This project was completed as part of the CS50's Introduction to Artificial Intelligence with Python course at Harvard University.

## Usage

To run the project, execute:
```bash
python degrees.py [directory]
```
where `[directory]` is either `small` or `large` (containing the CSV files representing the dataset).
