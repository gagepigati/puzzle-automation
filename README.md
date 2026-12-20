# Puzzle automation

**JavaScript · Canvas · Breadth-first search · [My portfolio](https://github.com/gagepigati)**

I worked on a browser puzzle solver that chooses where to place a block before a moving piece escapes. The script has to answer two questions on every turn. What does the board look like now? Which move makes escape harder?

## From pixels to a decision

1. Read the board from the browser canvas and classify cells as open, blocked, or occupied by the moving piece.
2. Treat each traversable cell as a node connected to its legal neighbors.
3. Temporarily block a candidate cell and run breadth-first search from the piece to the nearest open edge.
4. Compare the remaining escape routes, choose a move, and read the board again after it changes.

Breadth-first search works here because each move costs one step. It visits cells in order of distance, so the first reachable edge gives the shortest escape distance.

## Worked example

Suppose the piece has two independent paths to the edge. The left exit is two moves away and the right exit is four moves away. Each route has one narrow passage.

| Candidate action | Shortest remaining escape |
| --- | --- |
| Leave both routes open | 2 moves |
| Block the right passage | 2 moves |
| Block the left passage | 4 moves |

Blocking the left passage buys two moves in this example. A longer route still leaves the piece a way out, so the solver has to reconsider after each turn.

## Debugging and limitations

I track moves, rounds, and recovery attempts to help separate board-reading problems from poor move choices. A bad pixel classification can make an open route look blocked. A useful check is to compare the detected grid with the visible board before tuning the scoring rules.

The example illustrates the decision logic. It doesn't guarantee a win against every response.
