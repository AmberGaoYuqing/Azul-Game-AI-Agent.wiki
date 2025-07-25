# Experiments and Analysis

We have three technologies: **Minimax**, **Greedy**, and **BFS**. To ensure a systematic comparison, we decided to experiment with two phases: first by testing the different versions within each technology to identify the best version, and then by comparing the best versions across the three technologies. Also, to minimize randomness and ensure reliable conclusions, we conduct 30 matches for each comparison and use the average results.

## Experiments

### **Experiment Design**
#### **Step 1: Intra-Technology Version Comparison**
- Identify the best version within each technology through match-ups:
  - `Minimax_v1` vs. `Minimax_v2` vs. `Minimax_v3`
  - `Greedy_v1` vs. `Greedy_v2` vs. `Greedy_v3`
  - `BFS_v1` vs. `BFS_v2` vs. `BFS_v3`

- **30 games** per match-up to ensure consistency.  
- Record:
  - **Wins per version**
  - **Average score difference**

#### **Step 2: Inter-Technology Best Version Comparison**
- Select the best versions from Step 1:
  - Example: `Best_Minimax`, `Best_Greedy`, `Best_BFS`.

- Conduct **30 games** between these selected best versions to find the optimal technology.

### **Results Display**
#### **Inter-Technology Best Version Comparison**

| Match-up                  | Wins (30 Games) | Average Score Difference |
|---------------------------|----------------|---------------------------|
| `Best_Minimax` vs `Best_Greedy` | 29:1     | +28.43                      |
| `Best_Minimax` vs `Best_BFS`    | 29:1     | +31.96                      |
| `Best_Greedy` vs `Best_BFS`     | 16:14     | +4.0                      |

![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/Best_Minimax%20Vs%20Best_Greedy.png)
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/Best_Minimax%20Vs%20Best_BFS.png)
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/Best_Greedy%20Vs%20Best_BFS.png)

#### **Best Overall Technology**: **Minimax (Highest win rate and most stable performance)**.

### **Comparation**
**1. Compare Best Minimax and Best Greedy:**
The greedy agent focuses on maximizing immediate rewards without fully considering the long-term impact of penalties. It selects actions based on the highest short-term gain, often ignoring whether the pattern lines have enough space. As a result, excess tiles spill onto the floor line, incurring penalties. This behavior occurs because the agent prioritizes immediate scores over strategic planning and lacks a mechanism to avoid future penalties in its evaluation. In contrast, minimax considers both current and future outcomes by simulating multiple game states, balancing rewards with potential risks. It accounts for opponent actions and uses lookahead to minimize penalties and optimize long-term performance, making it more effective in handling complex scenarios and achieving consistent success.
![Demo 1](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/Amber/wiki-template/images/Best_Minimax%20Vs%20Best_Greedy.gif)

**2. Compare Best Minimax and Best BFS**
The greedy agent prioritizes immediate rewards, selecting actions for short-term gain without considering future penalties, this can often lead to excess tiles on the floor line. This lack of foresight results in poor penalty management and suboptimal long-term performance. In contrast, the minimax agent evaluates both immediate and future outcomes, balancing rewards with the potential risks of penalties. Through lookahead and opponent modeling, minimax avoids unnecessary penalties and makes more strategic decisions. While greedy is faster and efficient for quick decisions, minimax’s depth and strategic planning make it more effective in managing complex scenarios and achieving better long-term results.
![Demo 2](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/Amber/wiki-template/images/Best_Minimax%20Vs%20Best_BFS.gif)

**3. Compare Best Greedy and Best BFS:**
The greedy agent focuses on selecting actions that provide the highest immediate reward, evaluating each move based on short-term gains without exploring future states deeply. The BFS agent, on the other hand, explores all possible actions at the same depth level, ensuring no potential move is overlooked. However the BFS agent still suffers from state explosion and limited depth awareness. Therefore, the greedy agent with its focused and faster decision-making is better at quickly capitalizing on immediate scoring opportunities due to its focused and faster decision-making, thereby allowing it to outperform BFS in scenarios where swift action and immediate gains are more impactful than exhaustive exploration.
![Demo 3](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/Amber/wiki-template/images/Best_Greedy%20Vs%20Best_BFS.gif)

---
After identifying our best-performing version, we uploaded the results to the server, with our best record reaching 4th place. However, as more teams submitted their results, our ranking fluctuated. As of October 15th, our position has varied between the 15th and 25th place range.

#### Group results: Game - 35/0/5 
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/Amber/wiki-template/images/Submission_result.png)
#### Tournament results: Position - 19
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/Amber/wiki-template/images/Tournament_results.jpg)

## Analysis


### Our First Agent - Minimax Approach

#### **1.Initial Basic Minimax**
##### **Description**
Minimax_v1 utilizes a **fixed-depth search** strategy with a depth of 8 to explore all possible actions and their outcomes. The agent integrates **alpha-beta pruning** to eliminate unnecessary branches, improving search efficiency. This version employs a **complex heuristic function**, which evaluates game states using multiple criteria, including pattern line scores, row and column bonuses, adjacent tile bonuses, floor penalties, and incomplete line penalties. The combination of these metrics allows for comprehensive state assessment. If the minimax search cannot yield a result within the allowed time, the agent falls back to an action that minimizes the number of floor tiles, reducing penalties.

##### **Strengths**
- **Comprehensive and Complex Heuristic Evaluation**:  
  The heuristic function considers multiple factors (e.g., pattern scores, adjacent tile bonuses, penalties), ensuring well-informed decisions. This allows the agent to handle various game scenarios effectively.
- **Efficient Search with Alpha-Beta Pruning**:  
  Pruning reduces the search space, enabling the agent to explore deeper within the given time frame.
- **Fallback Logic for Stability**:  
  If the search process fails to complete in time, the agent selects an action that minimizes penalties by reducing the number of floor tiles used.

##### **Weaknesses**
- **Highly Complex Heuristic Function**:  
  While the detailed evaluation improves decision-making, it adds computational overhead, potentially slowing down the search process under time constraints.
- **Limited Flexibility**:  
  The fixed-depth search of 8 can lead to suboptimal outcomes in dynamic scenarios where deeper exploration is necessary.
- **Time Constraints Impact Performance**:  
  Despite alpha-beta pruning, the complex heuristic can prevent the agent from fully exploring the search space within the strict time limit.


#### **2. Adding IDS for depth search and simplifying heuristic**

##### **Description**
Minimax_v2 introduces **IDS**, which increases the search depth incrementally starting from 1. This enables the agent to adapt better to the 0.9-second time constraint, allowing it to search as deeply as possible within the available time. The agent continues to utilize **alpha-beta pruning** to optimize search performance. The heuristic evaluation in Minimax_v2 is simplified, focusing only on key aspects such as actual score differences, pattern scores, and incomplete line penalties. If the search runs out of time, the agent falls back to a random action to ensure a valid move is always selected.

##### **Strengths**
- **Adaptive Search Depth**:  
  Iterative deepening allows the agent to adjust its search depth dynamically within the time limit, improving flexibility.
- **Alpha-Beta Pruning for Efficiency**:  
  Pruning ensures only relevant branches are explored, speeding up the search.
- **Time Management with Timeout Handling**:  
  The agent halts the search when the time limit is reached, ensuring timely decisions are made.

##### **Weaknesses**
- **Potential Shallow Searches**:  
  In complex game states, the agent may not explore deeply enough within the limited time, affecting decision quality.
- **Simplified Heuristic Evaluation**:  
  While faster, the simplified heuristic can overlook subtle game details, leading to less optimal outcomes.
- **Random Fallback Strategy**:  
  Relying on a random action as a fallback can result in suboptimal moves, especially in critical game moments.

#### **3. Adding Enhanced Heuristic**

##### **Description**
Minimax_v3 focuses on **unfilled pattern line penalties** with a squared weight, introducing a more severe penalty for incomplete lines. The agent dynamically increases search depth within the **0.9-second time limit**, aiming to make more accurate decisions while avoiding excessive penalties. If the minimax search cannot be completed within the time limit, the agent selects a random fallback action to ensure a valid move.

##### **Strengths**
- **Enhanced Heuristic Evaluation with Squared Penalties**:  The use of squared penalties for unfilled pattern lines adds greater weight to incomplete lines, encouraging the agent to prioritize actions that reduce these penalties.
- **Balanced Decision-Making**: By incorporating penalties for incomplete lines and rewards for pattern completion, the agent achieves a more nuanced evaluation of game states.

##### **Weaknesses**
- **Heuristic Complexity May Slow Down Performance**:  
  Although the squared penalty enhances decision-making, it increases the computational load, potentially limiting search depth in complex game states.
- **Random Fallback Strategy**:  
  If the search exceeds the time limit, the agent resorts to a random action, which may lead to suboptimal outcomes.
- **Potential Over-Penalization of Early Incomplete Lines**:  
  The squared weight penalty may result in overly conservative actions early in the game, affecting overall performance.

#### **4. Presort the action**

##### **Description**
Minimax_v4 builds upon previous versions with further optimization by introducing **desirability-based action ordering**. The `_get_best_actions()` method prioritizes actions that place tiles on pattern lines, reducing the need to resort to floor lines. This version continues to employ **iterative deepening search** combined with **alpha-beta pruning** to manage time constraints effectively. 

##### **Strengths**
- **Action Ordering for Efficient Search**: The `_get_best_actions()` method ranks actions based on their desirability, enabling the agent to explore promising actions first.

- **Improved Stability**:  Better error handling ensures smooth performance during gameplay.

##### **Weaknesses**
- **Increased Computational Complexity**: Action ordering adds extra processing, impacting performance under time constraints.
- **Random Fallback Strategy**: If the search exceeds the time limit, the agent selects a random action, which could result in suboptimal gameplay.


#### Conclusion

After comparing the four versions, Minimax_v3 demonstrated the best performance. Although we expected that the action presorting in Minimax_v4 would lead to better results, testing revealed that Minimax_v4 performed slightly worse than Minimax_v3. This suggests that while presorting actions improves decision efficiency, the added computational overhead may negatively impact performance under strict time constraints.

Minimax_v2’s iterative deepening strategy outperformed Minimax_v1, confirming that dynamic depth adjustment provides better flexibility and adaptability to time-limited scenarios. The comparison between Minimax_v3 and Minimax_v2 shows that more nuanced heuristics, especially with squared penalties for incomplete lines, allow for more balanced and informed decisions, leading to better gameplay outcomes.

| Match-up                  | Wins (30 Games) | Average Score Difference |
|---------------------------|----------------|---------------------------|
| `Minimax_v1` vs `Minimax_v2` | 0:30     | +35.53                      |
| `Minimax_v2` vs `Minimax_v3`    | 11:18     | +3.57                     |
| `Minimax_v3` vs `Minimax_v4` | 25:3     | -25.32                      |

![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/Minimax_v1%20Vs%20Minimax_v2.png)
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/Amber/wiki-template/images/Minimax_v2%20Vs%20Minimax_v3.png)
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/Amber/wiki-template/images/Minimax_v3%20Vs%20Minimax_v4.png)

#### Future Improvements

To optimize decision-making, we plan to introduce several enhancements to the evaluation function:

1. **Risk Scoring**: We aim to implement a risk score that considers the potential penalties, such as placing excess tiles on the floor line, versus the payoff of blocking opponents or scoring. By balancing penalties with rewards, the agent can make more informed decisions based on the overall benefit of the action.

2. **Strategic Tile Sacrifice**: This improvement would involve intentionally placing tiles on the floor line to avoid unfavorable tiles in future rounds. By sacrificing tiles now, the agent can manage uncertainty and ensure better control in the next round. The evaluation function will penalize actions that leave the player with undesirable tiles while rewarding strategic sacrifices.

3. **Blocking Opponents**: We plan to prioritize actions that prevent opponents from completing rows or scoring. If two actions have equal priority, the one that more effectively blocks an opponent will be chosen. This strategy will improve the agent’s ability to disrupt its opponents’ plans and gain a competitive edge.

---

### Our Second Agent - Greedy Approach 

#### 1. Initial Basic Greedy Agent  
##### Description 
My first implementation of a greedy algorithm for the game Azul focuses on selecting an action that minimizes penalties by reducing the number of floor tiles filled for the agent. The agent first retrieves all legal actions available in the current game state and simulates each action's outcome by generating successor states. The algorithm evaluates each action based on how many floor tiles the agent will have after the move. The action that results in the fewest floor tiles being filled is selected as the "best" action. This approach is greedy because it only considers the immediate outcome of minimizing penalties rather than planning for long-term benefits or broader game strategies. 

##### Strengths 

- **Simplicity and efficiency**: This greedy is simple to implement and computationally efficient. By only focusing on minimizing penalties, the agent can quickly select an action without needing to explore deeper future consequences, making it suitable for situations where quick decisions are needed. 

- **Minimizes Immediate Penalties**: By prioritizing actions that lead to fewer floor tiles being filled, the algorithm can choose action that avoid immediate negative consequences and penalty accumulation.   

##### Weaknesses 

- **Short-Sightedness**: Since the algorithm only considers the immediate outcome of an action, it lacks foresight. It does not account for how current decisions may impact future opportunities or game states.  

- **Lack of Strategic Depth**: The algorithm does not incorporate any advanced strategy or consideration of the broader game context, such as tile patterns, player interaction, or long-term goals, it may miss more complex opportunities to maximize points or disrupt opponents, limiting the agent's overall competitiveness in the game. 


#### 2. Enhanced Heuristic with comprehensive scoring consideration 

##### Description 

To improve the basic greedy algorithm, I enhanced the decision-making process by introducing a reward-based evaluation system. I added the CalculateRoundScore function to enhance the scoring mechanism for evaluating actions. This function computes a more comprehensive score by taking into account various factors beyond just avoiding penalties. It includes bonuses for completing rows and columns, extra points for placing tiles in the center of the grid, and rewards for completing patterns on the player’s wall. Additionally, it incorporates round scores and end-game bonuses from the game mechanics. As a result, the agent can now select actions that maximize both immediate and long-term rewards, leading to more strategic decision-making. 

##### Strengths 

- **Long-Term Planning**: Unlike the previous version, this version accounts for both immediate round scores and end-game bonuses, helping the agent make decisions that could benefit it in the long run. 

- **Comprehensive Scoring**: The inclusion of the CalculateRoundScore function makes the algorithm more strategic by considering various aspects of scoring, such as completing rows, columns, and placing tiles in key positions. This allows the agent to make more informed decisions based on overall game strategy rather than just minimizing penalties.  

##### Weaknesses 

- Not enough emphasis on minimizing penalties: One significant weakness of this greedy algorithm is that it does not place enough emphasis on minimizing penalties, particularly the accumulation of floor tiles, which can lead to substantial point deductions in the game.  

#### 3. Adding More Detailed Evaluation of Penalties 

##### Description 
To improve the basic greedy algorithm, I enhanced the scoring system by introducing a more detailed evaluation of both penalties and rewards. I added a quadratic penalty for unfilled pattern lines through the deduct_unfilled_pattern_line function, which penalizes the player more heavily for leaving pattern lines incomplete. Additionally, I incorporated the floor_penalty function to account for penalties associated with tiles placed on the floor line, ensuring that the agent now carefully considers the negative impact of excess tiles. 

##### Strengths 

- **Balanced Penalty and Reward System**: This version provides a more comprehensive evaluation by considering both rewards (e.g., pattern completion, center placement) and penalties (e.g., unfilled pattern lines, floor penalties). This balance leads to more informed and strategic decision-making, as the agent can now avoid costly mistakes while still focusing on maximizing its score.  

- **Quadratic Penalty for Unfilled Patterns**: The introduction of a quadratic penalty for unfilled pattern lines ensures that the agent is penalized more heavily if it leaves more lines incomplete. This discourages actions that could leave tiles stranded in patterns, thus forcing the agent to consider the long-term consequences of such moves. 

- **More Strategic Depth**: The inclusion of various penalties alongside rewards results in a more sophisticated decision-making process, as the agent is less likely to focus solely on maximizing immediate rewards and more likely to choose actions that offer long-term benefits with minimal penalties. 
  

##### Weaknesses 

- **Increased Complexity and Computation Time**: The added complexity of calculating both quadratic penalties for unfilled patterns and floor penalties increases the computational cost, which may slow down decision-making 

- **Greedy Limitation**: While this version improves on penalty awareness, it still lacks long-term planning beyond the immediate next move, which is the common limitation of a greedy algorithm, as the algorithm focuses on maximizing immediate rewards and minimizing penalties but does not look ahead to multiple future states

#### Conclusion 

Through step-by-step improvements, my greedy agent evolved from a simple search algorithm to a more intelligent agent with enhanced heuristics, comprehensive scoring mechanisms, and more detailed penalty management. Its performance improvement can be observed through 30 games experiments, in which each newer version performs better against the older one. The second version of greedy algorithm with enhanced heuristic along with comprehensive scoring consideration wins 29 of the total 30 games against the first version of the greedy, and the final version of the greedy that adds more detailed version of penalties went 17 to 13 against the previous second version. The final version is tested on server and manages to win 25 out of 40 games against the online AI agent.  This shows the agent has become significantly stronger through incremental improvements, However, there is still room for further optimization to improve its overall strategy. 


| Match-up                  | Wins (30 Games) | Average Score Difference |
|---------------------------|----------------|---------------------------|
| `Greedy_v1` vs `Greedy_v2` | 1:29     | +46.77                      |
| `Greedy_v2` vs `Greedy_v3`    | 13:17     | +3.7                      |

![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/greedy_v1%20Vs%20greedy_v2.png)
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/greedy_v2%20Vs%20greedy_v3.png)

#### Future Improvements 

1. **Improved Heuristic Function**: Introduce a risk-aware factor that evaluates whether taking a penalty in the short term could lead to a larger reward in subsequent rounds. The agent could calculate the expected value of risky moves (such as filling a pattern line or completing a column) and make decisions based on a trade-off between short-term penalties and long-term gains. 

2. **Add Heuristic Weighting**: Introduce a heuristic weighting system that adjusts the importance of different scoring components (e.g., rewards, penalties, floor tiles, pattern completion) based on the stage of the game. For example, as the game progresses, the penalty for floor tiles might become less significant than completing a row or column, and the algorithm could adapt accordingly. 
---

### Our Third Agent - BFS Approach
#### 1. Initial Basic BFS Agent

##### Description
In the first stage, I implemented a basic Breadth-First Search (BFS) algorithm to make decisions in the game. BFS systematically explores all possible legal actions at each level of depth, treating all actions equally without any prioritization or heuristic evaluation.

##### Strengths
- **Systematic Exploration**: BFS guarantees that all possible actions are explored at each depth, ensuring no strategies are overlooked.
- **Simple and Easy to Implement**: The basic BFS algorithm is straightforward and can return a valid action within the time limit.

##### Weaknesses
- **Lack of Prioritization**: BFS doesn't consider the value of different actions, leading to inefficient searches.
- **Time Constraints**: Since all actions are treated equally, BFS struggles to find the optimal solution within the limited time frame, especially in complex game states.


#### 2. Adding Enhanced Heuristic

##### Description
To improve the basic BFS, I added a heuristic evaluation function (`CalculateRoundScore()`) to calculate the value of each game state. This heuristic function considers penalties for unfilled pattern lines, floor penalties, and bonuses for completing rows and columns. It helps the agent prioritize higher-value actions that are more likely to lead to higher scores.

##### Strengths
- **Improved Search Efficiency**: The heuristic function helps the agent prioritize actions that are more likely to lead to higher scores, thus improving search efficiency.
- **Better Decision-Making**: The agent can now evaluate the benefit and cost of each action more intelligently, leading to better short-term decisions.

##### Weaknesses
- **Issue with Equal Scoring**: In some cases, multiple actions can result in the same score, making it difficult for the agent to differentiate between actions when selecting the best one.



#### 3. Adding TieBreaker Mechanism

##### Description
I introduced the **TieBreaker** mechanism to solve the issue of multiple actions having the same score. The TieBreaker mechanism records the timestamp of each action, and when multiple actions have the same score, it selects the action that was explored first, ensuring consistent and stable action selection.

##### Strengths
- **More Stable Action Selection**: The TieBreaker ensures that when actions have the same score, the agent consistently selects the first action explored, reducing randomness in decision-making.
- **Reduced Confusion**: In complex game states, the TieBreaker mechanism reduces the randomness caused by equal scores, making the agent’s decisions more reliable.

##### Weaknesses
- **Limited to Short-Term Decision-Making**: While the TieBreaker improves decision-making for equal scores, it doesn’t enhance the agent’s ability to explore deeper game states.
- **Breadth-First Limitation**: BFS is still limited by its breadth-first approach, which struggles with deep strategy exploration in more complex situations.


#### Conclusion

Through step-by-step improvements, my BFS agent evolved from a simple search algorithm to a more intelligent agent with heuristic evaluation and a TieBreaker mechanism. The below table shows significant enhancements in short-term decision-making and action consistency, and we can clearly see that `BFS_v3` is the `Best_BFS`. However, there is still room for further optimization to improve its overall strategy.

| Match-up                  | Wins (30 Games) | Average Score Difference |
|---------------------------|----------------|---------------------------|
| `BFS_v1` vs `BFS_v2` | 0:30     | +20.27                      |
| `BFS_v2` vs `BFS_v3`    | 2:28     | +27.23                      |

![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/bfs_v1%20Vs%20bfs_v2.png)
![](https://github.com/COMP90054-2024s2/a3-azul-ai-planing/blob/master/wiki-template/images/bfs_v2%20Vs%20bfs_v3.png)


#### Future Improvements

1. **Improved Heuristic Function**: Introduce a more sophisticated heuristic that considers long-term strategies and potential opponent actions. This will help the agent better evaluate the long-term impact of each move, not just the immediate score.

2. **Iterative Deepening Search (IDS)**
   - **Description**: Iterative Deepening Search (IDS) is an enhancement to BFS. It works by performing shallow searches first and then gradually increasing the search depth, ensuring deeper strategies are explored as time allows.
   - **Strengths**: IDS returns an optimal action within the time limit by gradually deepening the search. It ensures that even if time runs out, the agent will return a valid action from the shallow search. If there’s enough time, IDS explores deeper strategies and provides more optimal decisions.
   - **Significance**: By implementing IDS, the agent can return reasonable decisions within a short time frame while progressively exploring deeper strategies when time permits.

3. **Enhanced Risk Evaluation**: Add a risk evaluation mechanism that allows the agent to make strategic sacrifices when necessary. This will help the agent manage uncertainty in future rounds, making calculated decisions that involve potential short-term losses for long-term gains.
