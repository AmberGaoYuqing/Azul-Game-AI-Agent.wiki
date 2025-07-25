# AI Method 1 - MinMax

# Table of Contents
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)
 
## Motivation  
We designed a heuristic search combined with the minimax algorithm to model this problem. Since Azul is a perfect information game, minimax can ensure that the agent evaluates the best possible move by considering both its own and the opponent's future actions. The goal is to find a strategy that maximizes the player's gain while limiting the opponent’s score, fitting well with Azul's competitive nature.

[Back to top](#table-of-contents)

## Application  

### Model Problem

In the state-space model, we need to define some problem-solving statements.

**S(p) = (S, S₀, Sg, A, F, c)**

#### 1. S: Set of States
In AUZL, a state represents the current configuration of the game at a given time. The state includes the positions of tiles on the board, the state of each player's grid, the pattern lines, the floor line, and the score of each player.

- **Player-specific state (for each player)**:
  - The number of tiles on the player's pattern lines (`lines_number`).
  - The grid state (`grid_state`), shows where the tiles are placed.
  - The number of tiles on the player's floor line (`floor`).
  - The score (`score`) and penalties.

- **Common state**:
  - The available tiles in the center and the factories.
  - The current and upcoming first-player.

#### 2. S₀: Initial State
The initial state in Azul is the starting configuration of the game, which sets up the board, the tiles, and the players’ starting configurations.

- All tiles are set up in the factories and the center pool.
- Both players have empty grids and pattern lines, no tiles on the floor line, and a score of zero.

#### 3. Sg: Goal State
The goal state in Azul is not fixed until the game ends, which is when a player has completed a row on their grid. However, at each turn, the agent aims to transition from the current state to a more desirable state (higher score, fewer penalties). This state evaluation is performed via a heuristic.

#### 4. A: Set of Actions
The set of actions in Azul includes:

- Selecting tiles from a factory or the center pool.
- Placing tiles on the player's pattern lines or floor lines.

Actions are generated using the `getLegalActions()` function, which returns all the valid actions a player can take in a given state.

#### 5. F: Transition Function
The transition function defines how the game moves from one state to another when an action is taken, represented by `generateSuccessor()`. In Azul, this involves:

- Updating the player's grid and pattern lines.
- Moving tiles from the factories or center to the player's board.
- Adjusting the floor line and applying penalties.
- Updating the common tile pool (center and factories) for the next round.

#### 6. c: Cost Function
The cost can be considered negative factors that reduce a player's score. In Azul, the `evaluate_score()` function is used to evaluate the minimum cost, which includes:

- **Actual score**: Combines the score from the current round (`ScoreRound()`) and end-of-game bonuses (`EndOfGameScore()`).
- **Penalties**: For tiles placed on the floor line, associated with some weight. Higher lines (top rows) impose heavier penalties if incomplete because they are generally shorter and easier to complete. So the top line has higher priority.
- **Bonuses**: For optimizing the player's grid or completing rows/columns. When a row is filled, the player receives a bonus of 2 points. If the entire column is filled, the player receives a bonus of 7 points.

### Algorithm
To select an action, we use **Iterative Deepening Search (IDS)** to manage the time constraints effectively. The algorithm starts with a shallow search at depth 1 and stops when time exceeds the limit:

```
if time.time() - start_time > THINKTIME:
    break
```

This ensures that even if the search is cut short by the time limit, the agent still has a viable action to return.

Once the depth is set, we use the **Minimax** algorithm to explore all possible legal actions. The Minimax algorithm alternates between maximizing the agent’s score and minimizing the opponent’s score. The search recursively generates new game states:

```python
new_state = self.game_rule.generateSuccessor(deepcopy(state), action, self.id)
```
and evaluates them using the `evaluate_score()` function.


To further improve efficiency, we use **Alpha-Beta Pruning**. If a branch’s evaluation doesn’t improve the current best option, it’s skipped:

```python
if beta <= alpha:
    break
```
This means only the most relevant actions are considered.


### Heuristic Function
The heuristic function assigns a value to each game state during the minimax search. This value represents the desirability of the state from the agent's perspective.

**`Evaluate_score(self, state)`**: This is the core heuristic function that calculates the total score for a given game state. It compares the agent's score with the opponent’s score based on three components:

- **Actual score difference**: Represents the difference in points between the agent and the opponent, which is the primary goal of the game.
- **Pattern score difference**: Gives bonuses for completing rows and columns, which are critical objectives in the game and provide extra points.
- **Unfilled line penalty difference**: Accounts for penalties incurred by not completing lines. These penalties are important as incomplete lines reduce efficiency.

**The final score is calculated as**:

```
total_score = actual_score_diff + pattern_score_diff + unfilled_diff
```

- **1. `get_actual_score(self, state, player_id)`**:
  Calculates the actual score of a player by adding up the points from the current round (`ScoreRound()`) and the bonus points calculated at the end of the game (`EndOfGameScore()`).

- **2. `get_pattern_score(self, state, player_id)`**:
  Calculates bonuses for completing rows and columns.
  - **Row bonus**: Each completed row adds 2 points.
  - **Column bonus**: Each completed column adds 7 points.

- **3. `get_deduct_unfilled_pattern_line(self, state, player_id)`**:
  Calculates the penalty for each incomplete line. The idea is that the more unfilled lines a player has, the higher the penalty they receive, and this penalty is amplified by squaring the number of unfilled lines
  `score -= count * count`.

[Back to top](#table-of-contents)

## Solved Challenges
The primary challenge with the Minimax algorithm is the time constraint. Since Minimax takes both the agent's decisions and the opponent's responses into account, it has to analyze not only the current turn's game state but also the future states across several turns, this will cause significant computation. As mentioned before, we use IDS and alpha-beta pruning to solve this problem.

Once the search loop terminates (either due to time constraints or having fully explored all possible depths), the best_action will be returned. This ensures the agent finds the best possible action within the given time. Alpha-beta pruning cutting off branches in the game tree reduces the number of nodes that need to be explored, improving overall performance and reducing computation time.

[Back to top](#table-of-contents)


## Trade-offs  
We used the Minimax with a heuristic function, enhanced by Alpha-Beta pruning and IDS, to balance computational efficiency and decision quality for Azul’s complex. We also experimented with action pre-ordering to further optimize pruning but did not expect the results. Below are some analyses of each technique’s pros and cons that guided our design decisions.


### 1. Minimax Algorithm
The Minimax algorithm suits Azul's perfect-information nature. We optimized it with **Alpha-Beta pruning**, **IDS**, and **Heuristic Function** to ensure effective decisions within the time limit.

#### 1.1 Alpha-Beta Pruning

### *Advantages*  
Alpha-Beta pruning improves the efficiency of Minimax by reducing the number of nodes explored. It ensures deeper searches can be performed within the same time frame by pruning branches that do not influence the final decision. When applied correctly, this technique preserves the optimality of Minimax's results.

### *Disadvantages*
However, its effectiveness depends heavily on the order in which actions are evaluated. Without proper prioritization, the algorithm may perform redundant evaluations, reducing the benefits of pruning.

#### 1.2 Iterative Deepening Search (IDS)

### *Advantages*  
IDS incrementally increases search depth, ensuring that the algorithm returns a result within the 0.9-second time limit. When time allows, IDS searches deeper to find optimal solutions. 

### *Disadvantages*
Repeated evaluations of shallow states can waste computational resources, reducing overall efficiency.

#### 1.3 Heuristic Evaluation Function

### *Advantages*  
The heuristic evaluation function assigns scores to game states when the search terminates early, helping the Minimax algorithm make reasonable decisions under time constraints. This function considers key factors in Azul, such as score differences, penalties for incomplete lines, and pattern bonuses, ensuring that the decisions align with game objectives. The function is also adaptable, allowing adjustments to the weights of different factors to emphasize specific strategies, like blocking the opponent. 

### *Disadvantages*
If poorly designed, it may misjudge the value of a state, leading to suboptimal decisions. Finding the right balance between multiple factors requires extensive testing and may not yield the best results within a short period.

To simplify complexity, we chose to use a straightforward scoring method based on the difference between players' scores, ensuring efficiency and realistic assessments.


### 2. Action Pre-Sorting

### *Advantages*
Pre-sorting action can improve Alpha-Beta pruning efficiency by prioritizing high-value moves, triggering pruning earlier, and increasing efficiency, enabling deeper and faster searches. 

### *Disadvantages*
The computational overhead introduced by sorting actions sometimes outweighed the pruning benefits. Additionally, when the heuristic function failed to prioritize actions correctly, the algorithm explored irrelevant paths, undermining the effectiveness of pruning. Over-relying on pruning also created an imbalance, potentially missing valuable paths and decreasing decision quality.

We attempted Action Pre-Sorting to enhance Alpha-Beta pruning by evaluating promising actions first. However, the results did not meet expectations, so we abandoned this method.

[Back to top](#table-of-contents)

## Future improvements  
Two improvements might improve the overall decision-making process, computational efficiency, and strategic gameplay.

### Algorithm Optimization
To improve the efficiency of the algorithm, especially under time constraints, we plan to focus on refining the Minimax algorithm to find better solutions more quickly.

**Negamax**
One future improvement is to implement the **Negamax** variation of Minimax. Negamax simplifies the code by treating both players symmetrically, eliminating the need to handle maximizing and minimizing players separately. By flipping the sign of the evaluation value, Negamax can achieve the same results as Minimax while making the code more concise and potentially reducing computational overhead.

### Strategy Optimization
To further enhance decision-making, several strategies can be incorporated into the evaluation function to account for various gameplay scenarios.

#### 1. Risk Scoring:
we plan to introduce a **risk score** in the evaluation function. This score will account for actions that result in penalties, such as placing excess tiles on the floor line. However, if the payoff (e.g., preventing the opponent from scoring or completing a row) outweighs the risk, the action can still be favorable.

```
Risk Score = Penalty × W_p - Payoff × W_o
```

Where `Penalty` is the number of tiles placed in the floor line, `Payoff` is the benefit from blocking the opponent or scoring, and `W_p` and `W_o` are weights assigned to the penalty and payoff, respectively.

#### 2. Strategic Tile Sacrifice:
In future improvements, we would also implement strategies that involve intentionally sacrificing tiles by placing them in the floor line. This would help manage uncertainty in the next round. For example, if the remaining tiles in the pattern line are limited, this sacrifice could prevent the player from being forced to place unwanted tiles in the next round. we will add a evaluation function that penalizes actions likely to leave unfavorable tiles in future rounds. If a sacrifice leads to better control in future rounds, it can be considered a valid move.
![GitHub](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/minmax_improvement.png)


#### 3. Blocking Opponents:
Another strategic improvement involves prioritizing actions that can prevent opponents from completing rows or scoring. For instance, if the opponent needs a specific tile to complete a row but the player's priority for that tile is low, choosing that tile would block the opponent and reduce their scoring potential. If two actions have equal priority, the one that blocks the opponent more effectively will be preferred.


[Back to top](#table-of-contents)
