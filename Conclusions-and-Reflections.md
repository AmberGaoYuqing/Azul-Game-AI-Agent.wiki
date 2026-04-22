## Conclusions and Learnings

Our team have implemented three runnable methods that can run an autonomous Azul AI agent, **minimax**, **greedy** and **BFS**. Each method has undergoes different stages of refinement and improve from a basic search algorithm to a more intelligent agent with enhanced heuristic and mechanism that respond well to the state of the Azul game. 

Upon pitting the three algorithm's best version against each other, it was found that minimax came on top, winning 29 out of 30 matches against both greedy and BFS, this standing is followed by greedy and BFS, in which after 30 matches between the two algorithm, the result is 16:14 in favor of greedy. 
- **Minimax**: 29 wins out of 30 matches against both Greedy and BFS.
- **Greedy vs BFS**: After 30 matches, Greedy won 16.

#### **Analysis of Algorithm Performance:**
- **Greedy Agent**: The greedy agent maximizes immediate rewards but can receive penalties from excess tiles due to its lack of long-term planning.

- **BFS Agent**:  BFS explores all actions evenly but suffers from state explosion and limited depth awareness. However, the greedy agent outperforms BFS by capitalizing on quick scoring opportunities more efficiently. 

- **Minimax Agent**: Minimax surpasses both by balancing immediate and future outcomes through lookahead and opponent modeling, making it more effective in handling complex scenarios and achieving consistent long-term success. 

The minimax also perform well on the server test and tournament, on server the agent obtain 35 wins out of total 40 played games and in tournament our agent achieved a rank of 19 out of 181 competitors. 
- On the **server**, the Minimax agent secured **35 wins out of 40 games**, demonstrating its strong performance against diverse opponents.
- In the **tournament**, our Minimax agent ranked **19th out of 181 competitors**, proving its competitiveness among a large pool of AI agents.


There is still room for improvement for all algorithm including the final minimax version we used to compete with other teams. But at the end, our team's progress demonstrates our ability to develop competitive AI agents for Azul that can outperform majority of opponents, showcasing a clear understanding of strategic planning, heuristic refinement, and efficient decision-making in a complex game environment.