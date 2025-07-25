# AI Method 2 - Greedy Algorithm

# Table of Contents
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved Challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future Improvements](#future-improvements)

## Motivation  
We chose the greedy heuristic algorithm as our second method. By employing a greedy strategy, the agent can quickly evaluate all possible legal actions, assess their immediate outcomes using well-defined heuristics, and select the most promising move. This approach ensures that the agent remains responsive and competitive, making smart choices that align with winning strategies without compromising on speed or computational efficiency.

[Back to top](#table-of-contents)

## Application  
### Model Problem
In the state-space model, we need to define some problem-solving statements:  

**S(p) = (S, S₀, Sg, A, F, c)**

#### 1. S: Set of States
  In the context of the greedy algorithm, each state represents a snapshot of the game at a particular decision point. The state includes:
  
  **Player-specific state (for each player)**:  
  - Pattern Lines (`lines_number`): The number of tiles placed on each pattern line.  
  - Grid State (`grid_state`): The configuration of tiles on the player's wall.  
  - Floor Line (`floor`): The number of tiles placed on the floor line, incurring penalties.  
  - Score (`score`): The current score of the player, including bonuses and penalties.  

  **Common state**:  
  - Available Tiles: The tiles remaining in the center and factories.  
  - Current and Upcoming First-Player: Indicates which player will be the first in the next round.  

#### 2. S0: Initial State
  The initial state for the greedy algorithm is identical to the game's initial state:  
  - Tile Setup: All tiles are distributed in the factories and the center pool.  
  - Player Configurations: Each player starts with empty pattern lines, empty grids, no tiles on the floor line, and a score of zero.  
  - First-Player Determination: The first player is randomly selected or determined based on game rules.

#### 3. Sg: Goal State
  For the greedy algorithm, the goal state is dynamic and not fixed until the game concludes. Instead, the algorithm focuses on progressively moving towards more desirable states. The agent aims to maximize immediate benefits, such as:
  - **Maximizing current score:** Selecting actions that yield the highest immediate score increase. 
  - **Minimizing penalties:** Choosing moves that reduce the number of tiles on the floor line to avoid negative points. 
  - **Optimizing tile placement:** Strategically placing tiles to complete rows or columns, securing bonuses. 
  The greedy algorithm employs a heuristic evaluation (CalculateRoundScore) to assess and prioritize these immediate gains without considering long-term consequences. 

#### 4. A: Set of Actions
  The set of actions available to the agent under the greedy algorithm remains consistent with the game's rules: 
  - **Selecting Tiles: **
    - **From a Factory:** Choosing all tiles of a specific color from a selected factory. 
    - **From the Center Pool:** Taking tiles from the central area, which also grants the first-player token. 
  - **Placing Tiles:** 
    - **On Pattern Lines:** Assigning selected tiles to one of the five pattern lines, each with a specific tile capacity. 
    - **On the Floor Line:** If the chosen pattern line cannot accommodate the selected tiles, excess tiles are placed on the floor line, incurring penalties. 
  The `getLegalActions()` function generates all valid actions based on the current state, ensuring that the agent only considers feasible moves.

#### 5. F: Transition Function
  The transition function defines how the game state evolves when an action is executed:
  - **Tile Movement:** 
    - **From Factory or Center to Pattern Line:** Moves the selected tiles to the designated pattern line. 
    - **Excess Tiles to Floor Line:** Any tiles that don't fit on the pattern line are moved to the floor line, applying penalties. 
  - **Grid and Score Updates**: 
    - **Completing Rows/Columns:** Updates the grid state when a row or column is completed, granting bonuses. 
    - **Applying Penalties:** Adjusts the score based on the number and placement of tiles on the floor line. 
  - **Tile Pool Refresh:** 
    - **Refilling Factories and Center:** After tile placement, the factories and center are replenished with tiles for the next round. 
  - **First-Player Token Management:** 
    - **Determining Next First Player:** Updates which player will be the first in the subsequent round based on tile selection from the center. 
  The `generateSuccessor()` method encapsulates these transitions, ensuring the game progresses logically after each action.

#### 6. C: Cost Function
  In the greedy algorithm, the cost function (c) is designed to evaluate the desirability of transitioning from one state to another based on immediate gains and penalties. It incorporates: 
  - **Score Calculation**: 
    - **Round Score (ScoreRound()):** Points earned from tile placement and completing patterns. 
    - **End-of-Game Score (EndOfGameScore()):** Additional points awarded at the game's conclusion for completed rows, columns, and sets. 
  - **Penalty Assessment**: 
    - **Floor Line Penalties:** Negative points calculated based on the number and severity of tiles placed on the floor line. The penalties increase quadratically with the number of unfilled lines to discourage tile dumping. 
  - **Bonus Optimization**: 
    - **Row Completion Bonus:** +2 points for completing a row. 
    - **Column Completion Bonus:** +7 points for completing an entire column. 

  The `CalculateRoundScore` heuristic combines these factors to provide a quantitative measure of the state's quality, guiding the agent to make moves that maximize immediate score gains while minimizing penalties. 

### Greedy Execution  
When faced with the current game state, the agent first retrieves all legal actions using the `GetActions` method. It then simulates each possible action by generating successor states and calculates a score for each using the `CalculateRoundScore` function, which assesses factors like tile placements, penalties, and potential bonuses to determine a score for each action. The agent compares these scores and chooses the action that maximizes its immediate reward, effectively optimizing its current position without delving into future possibilities. 

### Heuristic function 

#### deduct_unfilled_pattern_line 

This component imposes penalties for any unfilled pattern lines on the player's wall, as unfilled pattern lines signify missed opportunities to complete tasks for the current round, which could lead to lost scoring potential in future rounds. The function counts the number of pattern lines that are not fully completed (lines_number[i] != i + 1) and applies a quadratic penalty (-count*count). This quadratic scaling ensures that the penalty increases more sharply with each additional unfilled line, strongly discouraging incomplete pattern lines, thus encouraging the agent to prioritize actions that lead to the completion of pattern lines, which can enhance future scoring opportunities and reducing the risk of accumulating penalties. 

#### floor_penalty 

This component calculates penalties based on the number of tiles placed on the floor line. As, tiles placed on the floor line result in point deductions, reflecting inefficient or forced tile placements that disrupt optimal game strategy. The function multiplies the number of tiles in each segment of the floor line by predefined penalty scores (FLOOR_SCORES[i]) and sums them up to determine the total penalty. By penalizing excessive floor line placements, the heuristic discourages the agent from making moves that would lead to tile dumping, and hence promoting more strategic tile placements, minimizing negative points and maintaining a cleaner, more efficient game state. 

#### get_pattern_score 

This component awards bonuses for completing entire rows and columns on the player's wall. As completing rows and columns not only enhances the player's score but also solidifies their position on the board, making it harder for opponents to disrupt their strategy. 

**Mechanism:** 

- **Row Completion Bonus:** +2 points for each fully filled row. 
- **Column Completion Bonus:** +7 points for each fully filled column. 

By rewarding the completion of rows and columns, the heuristic encourages the agent to focus on these strategic achievements. This drives the agent to make moves that not only yield immediate points but also contribute to long-term game success such as completion of row and column. 

#### center_score 

This component assesses and rewards the placement of tiles within the central areas of the player's grid. It assigns higher points to tiles placed in the very center of the grid and slightly lower points to tiles placed in the surrounding central cells. Strategic placement in the center of the grid is crucial as it enhances the player's ability to complete multiple rows and columns, thereby maximizing scoring opportunities. Central positions are often vital in controlling key areas of the board, making it more difficult for opponents to disrupt the player's strategy. 

The center_score function iterates through the player's 5x5 grid to evaluate tile placements: 

- **Central Cell (2,2):** If a tile is placed in the exact center of the grid, the function adds 2 points, reflecting its high strategic value. 
- **Surrounding Central Cells:** For tiles placed in cells that are adjacent to the center but not on the perimeter (i.e., positions where x > 0 and x < 4 and y > 0 and y < 4), the function adds 1 point per tile. 

This tiered scoring system prioritizes central dominance while still recognizing the importance of nearby positions. 

The heuristic encourages the agent to place tiles in the central areas. This strategic focus not only boosts immediate scoring through bonuses but also sets the foundation for future moves that can lead to the completion of rows and columns. Consequently, the agent is guided to make moves that enhance both its current score and its long-term positioning on the board, thus fostering a more competitive and effective gameplay strategy. 

#### Round Score and End-of-Game Bonuses 

These components incorporate scores derived from the game's core mechanics, reflecting the player's performance during each round and upon game completion. 

- **Round Score:** Represents the player's success in placing tiles, completing patterns, and overall efficiency during the current round. 
- **End-of-Game Bonuses:** Reward players for comprehensive achievements like completing multiple rows, columns, and specific patterns, which are crucial for determining the game's final outcome. 

- **Round Score (ScoreRound()):** Aggregates points earned from current round activities. 
- **End-of-Game Score (EndOfGameScore()):** Adds bonuses based on final game achievements. 

**Impact on Decision-Making:** These scores provide a holistic view of the player's performance, ensuring that the heuristic not only considers immediate gains and penalties but also aligns with the overall game objectives. This balance helps the agent make decisions that are beneficial both in the short term and contribute to a strong final standing. 

[Back to top](#table-of-contents)

## Solved-challenges 

### Challenge: 

Greedy algorithms inherently focus on immediate rewards, evaluating and selecting the best action based solely on the current game state without considering future consequences. This means the agent might focus on actions that maximize the current round's score while neglecting moves that could set up more advantageous positions in subsequent rounds. 

### Solution: 

The `CalculateRoundScore` heuristic is designed to incorporate both immediate and slightly future-oriented factors. By penalizing unfilled pattern lines and excessive floor tile placements, the agent is encouraged not just to maximize current scores but also to maintain a clean board that enables future scoring opportunities. Additionally, the inclusion of bonuses for completing rows and columns encourages the agent to set up multi-step strategies that not only evaluated based on a single move, but can also contribute to longer-term game success. 

[Back to top](#table-of-contents)

## Trade-offs 

### Advantages: 

- **Speedy Decision-Making:** The greedy algorithm evaluates each possible action only once, calculating its immediate reward without the need of deeper game state explorations. This simplicity ensures that decisions are made rapidly, adhering to the game’s 1-second per action constraint. 
- **Low Computational Overhead:** By limiting the action space, and avoiding complex data structures and recursive processes, the greedy algorithm ensures rapid and resource-efficient evaluations, thus minimizing resource consumption, making it suitable for environments with limited computational capacity. 

### Disadvantage: 

- **Inadequate Long Term Planning:** While the heuristic provides a more nuanced decision-making framework, the greedy algorithm still does not perform multi-step lookaheads and thus limits the agent's ability to anticipate and plan for future scenarios. This can lead the agent to miss strategic opportunities that require sacrificing short-term gains for more substantial benefits in future turns, such as setting up multiple pattern completions or blocking opponents' advantageous moves. This can cause the algorithm to not anticipate and adapt to evolving game states, potentially resulting in suboptimal overall performance. 

[Back to top](#table-of-contents)

## Future improvement 

## Caching and Memorization:

Implementing caching and memorization can significantly enhance the efficiency of the greedy algorithm by reducing redundant computations. By storing the results of previously evaluated game states, the agent can quickly retrieve scores without recalculating them each time, thereby speeding up the decision-making process. 

### Benefits: 

- **Reduced Computation Time:** By avoiding repeated calculations for identical game states, the agent can make decisions faster, ensuring compliance with the 1-second per action constraint. 
- **Enhanced Efficiency:** The caching mechanism optimizes resource utilization, allowing the agent to focus computational efforts on evaluating new and unique states. 

**Example of the implementation:**  

![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/greedy_improvement.png)

## Add Heuristic Weighting: 

Introduce a heuristic weighting system that adjusts the importance of different scoring components (e.g., rewards, penalties, floor tiles, pattern completion) based on the stage of the game. For example, as the game progresses, the penalty for floor tiles might become less significant than completing a row or column, and the algorithm could adapt accordingly. 

### Benefits: 

- **Improved Decision-Making:** By enabling the agent to better prioritize high-value actions when they are most impactful, it ensures that decisions are more aligned with the evolving game situation. 
- **Balanced Risk and Reward:** By adjusting the importance of penalties and rewards, the agent can strike a better balance between short-term risk management (e.g., avoiding penalties) and long-term rewards (e.g., completing patterns).

**Example of the implementation:**  

![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/Greedy_Improvement_2.png)

[Back to top](#table-of-contents)
