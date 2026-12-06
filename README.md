# Pyramide Game AI

This is an implementation of an ai using alpha-beta pruning with MinMax algorithm for a player of the game Pyramide.
It was done as an assignment for a course: Introduction to strategic interactions and Computational approach ot games @ CentraleSupelec.

The skeleton was provided and my contribution is in files `aiplayer.py` and `BAREYAN_sipan.py` as well as `playground.ipynb`

The genetic algorithm was done using the agent from the file `aiplayer.py` with modified sortmoves and alphabeta, while `BAREYAN_sipan.py` contains the final submission version, with a original alphabeta and alternative sortmoves approach and hardcoded rounded optimized constants found from 6th generation genetic algorithm winner.

## Approach
The approach is largely inspired by implementation of a genetic algorithm for one player game tetris, available on my github `https://github.com/bareyan/tetris`(
    Report https://www.researchgate.net/publication/379644499_Tetris_project_report
), reusing simmilar approaches, going more deep on analysis and optimization.

The central approach is to write 10 subheuristics by hand, each calculating a different aspect of the board, then use a genetic algorithm to optimize for constants that would multiply each subheuristic in the sum to get the final heuristic. 

The implementation of the genetic algorithm is in `playground.ipynb`

## Optimization
Using the results from the genetic algorithm, to calculate a correlation matrix between different subheuristics coefficients, and extract principal strategy directions, using a PCA, followed by further heuristic refinement. 
The results are used to optimize the algorithm performance by using subset of the original subheuristics depending on the current advancement in the game
