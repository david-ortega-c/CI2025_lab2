## 📑Laboratory 2 Issue
[Lab 2] The implemented solution is good and it performs well on all the different problems.

---

### 📒 General feedback
The solution is quite easy to follow and it uses a  nearest-neighbor greedy and Order Crossover, which are very good for this problem. The ```calculate_tour_greedy_1``` is a very good function for initialising the solution of the problem, which will later be tweaked using the evolution algorithm. But there are still some things that can be improved in order to get better performances and avoid getting stuck in some local minimum in which it is very easy to end up.

---

### ✅ Strengths
The implemented solution has some very good points which allow to get some good results:
1) The ```calculate_tour_greedy_1``` can create an initial solution for the problem in a very fast way, allowing later on to work on it with the evolutionary algorithm. Also when initialising the population with ```n_greedy```greedy solutions the starting node is chosen randomly, inserting in this way some randomness in the solution.
2) The Order Crossover (OX) fits very well the problem, since it tries to preserve the relative order of the nodes. And thanks to the fact there is a greedy initialisation the OX can create offspring able to perform better than their parents. In the TSP problem this kind of crossover can indeed preserve useful edges and subpaths, while at the same time introducing new combinations.
3) The tournament selection works very well and it is a simple but very well working solution.


---

### ❕Problems
There are some problems in this solution, some more critical and others smaller, but those things can be improved in order to get better results and exploit some properties of the problem:
1) The solution lacks a mutation operator. This can end up being a quite crucial problem, since there could be not enough exploration and the problem may get stuck in local bests. I implemented this function and at each generation there is a probability of 0.2 that an offspring is actually generated through mutation. This is a very standard implementation and there are far better ones, but this is just a suggestion in order to improve the solution. With this simple addition the algorithm can already perform slightly better, but you could obtain even better performances by using other mutation strategies, like Inversion or Insert Mutations.
2) The deterministic nature of the nearest-neighbor greedy approach lacks randomness. This may end up being a problem, because after that there is a small chance of getting stuck in local optimums. I would have done that instead of creating some purely greedy solutions and others in a purely random way.
3) The parameters are all static and do not tend to favor exploration at the beginning and exploitation at the end. For example the parameter k used in the tournament selection can be increased over time, in order to increase the selective pressure.
4) You could have exploited the properties of the problem, like that the matrix can be symmetric or the distances may respect the triangular inequality. In this way you could have differentiated the initialization and the crossover (now also the mutation) in order to exploit them.

---

### 💡 Suggestion
The solution is good and you did quite a great job in my opinion. I would just consider adding those few details in order to improve performances and follow the modern approach for evolutionary algorithms.


