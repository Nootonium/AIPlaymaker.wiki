### Tic Tac Toe

For our Tic Tac Toe AI, we employ a Neural Network model trained on a complete game tree. By generating the entire search space and training a model on the decisions that Minimax would make, we've created an AI that is both efficient and optimal. 

The trained model classifies the board states and predicts the best move that leads to the most promising outcome (win or draw). Given the simplicity and limited search space of Tic Tac Toe, this AI can quickly process the game state and determine the optimal move without extensive computation time. As a result, it can respond instantly, making for a smooth and challenging game experience.

### Connect Four

Our Connect Four AI utilizes the Monte Carlo Tree Search (MCTS) method for choosing optimal moves. MCTS combines the precision of tree search methods with the generality of random sampling. It can handle the increased complexity and larger search space of Connect Four compared to simpler games like Tic Tac Toe.

The AI uses heuristics to prioritize certain columns and detect potential winning conditions early on. It performs a large number of random simulations from the current game state and uses the results to decide on the most promising move. This enables it to continually improve its understanding of the game as it plays, making it a formidable opponent.

These two AI systems offer a robust and challenging gameplay experience, whether you're looking for a quick game of Tic Tac Toe or a more strategic session of Connect Four.