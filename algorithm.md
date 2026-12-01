Practical 1: Simple Reflex Agent (Vacuum Cleaner Agent)
Aim: To implement a simple reflex agent that cleans dirty rooms based on the current percept.
Algorithm
1. Start.
2. Initialize the environment with two rooms, A and B.
3. Assign the status of each room as Clean or Dirty.
4. Place the vacuum cleaner in an initial room.
5. Observe the current location and room status.
6. If the current room is Dirty, perform the SUCK action.
7. Else if the current location is A, move Right to B.
8. Else if the current location is B, move Left to A.
9. Update the environment after every action.
10. Repeat until both rooms are clean.
11. Display the final room states and actions performed.
12. Stop.

Practical 2: Breadth-First Search (BFS) and Depth-First Search (DFS)
Aim: To implement BFS and DFS for graph traversal.
A. BFS Algorithm
1. Start.
2. Initialize an empty queue.
3. Initialize a visited set.
4. Insert the starting node into the queue and visited set.
5. While the queue is not empty:
   - Remove the front node from the queue.
   - Display the removed node.
   - Visit all unvisited neighbours of that node.
   - Mark each neighbour as visited.
   - Insert each neighbour into the queue.
6. Repeat until the queue is empty.
7. Stop.
B. DFS Algorithm
1. Start.
2. Initialize an empty stack.
3. Initialize a visited set.
4. Push the starting node onto the stack.
5. While the stack is not empty:
   - Pop the top node.
   - If the node is not visited:
     - Mark it visited.
     - Display the node.
     - Push its unvisited neighbours onto the stack.
6. Repeat until the stack is empty.
7. Stop.

Practical 3: Uniform Cost Search (UCS)
Aim: To implement UCS for finding the least-cost path between the source and destination.
Algorithm
1. Start.
2. Initialize a priority queue with the source node and cost 0.
3. Initialize the cost of the source as 0.
4. Set the cost of all other nodes to infinity.
5. While the priority queue is not empty:
   - Remove the node having the lowest cumulative cost.
   - If the node is the goal, reconstruct and display the path.
   - Otherwise, explore its neighbouring nodes.
6. Calculate the new cost for every neighbour as:
\[
new\_cost = current\_cost + edge\_cost
\]

7. If the new cost is less than the previously recorded cost:
   - Update the cost of the neighbour.
   - Update its parent.
   - Insert it into the priority queue.
8. Repeat until the goal is reached or the queue becomes empty.
9. Display the least-cost path and total cost.
10. Stop.

Practical 4: Greedy Best-First Search and A* Search
Aim: To implement Greedy Best-First Search and A* for pathfinding.
A. Greedy Best-First Search Algorithm
1. Start.
2. Initialize a priority queue with the starting node.
3. Assign the heuristic value \(h(n)\) to each node.
4. Mark the starting node as visited.
5. While the priority queue is not empty:
   - Remove the node with the smallest heuristic value.
   - If it is the goal, display the path and stop.
   - Otherwise, explore its unvisited neighbours.
   - Mark neighbours as visited.
   - Insert neighbours into the priority queue using their heuristic values.
6. Repeat until the goal is reached or the queue becomes empty.
7. Display the result.
8. Stop.
Evaluation Function:
\[
f(n)=h(n)
\]

B. A* Search Algorithm
1. Start.
2. Initialize a priority queue with the source node.
3. Set the actual cost \(g(source)=0\).
4. Calculate the estimated cost using:
\[
f(n)=g(n)+h(n)
\]

5. Remove the node having the lowest \(f(n)\) value from the priority queue.
6. If the node is the goal, reconstruct and display the path.
7. Otherwise, explore its neighbouring nodes.
8. Calculate the new actual cost:
\[
g(neighbour)=g(current)+cost(current,neighbour)
\]

9. Calculate the neighbour's total evaluation:
\[
f(neighbour)=g(neighbour)+h(neighbour)
\]

10. If the new path is better, update its cost and parent and insert or update it in the priority queue.
11. Repeat until the goal is reached or the queue becomes empty.
12. Display the shortest path and total cost.
13. Stop.

Practical 5: Hill Climbing Algorithm
Aim: To implement Hill Climbing for solving an optimization problem such as 8-Queens or 8-Puzzle.
Algorithm
1. Start.
2. Initialize a random starting state.
3. Calculate the heuristic value of the current state.
4. Generate all neighbouring states.
5. Evaluate the heuristic value of every neighbour.
6. Select the neighbour with the best heuristic value.
7. Compare the selected neighbour with the current state.
8. If the neighbour is better, make it the current state.
9. If the current state is the goal or no better neighbour exists, terminate.
10. Otherwise, repeat Steps 4 to 9.
11. Display the final solution or local optimum.
12. Stop.
For 8-Queens: The heuristic can be the number of pairs of queens attacking each other. The goal is to minimize conflicts to zero.


Practical 6: Constraint Satisfaction Problem (CSP) Using Backtracking
Aim: To solve a CSP such as Map Colouring or Sudoku using Backtracking.
Algorithm
1. Start.
2. Define the CSP variables.
3. Assign a domain of possible values to each variable.
4. Define the constraints.
5. Select an unassigned variable.
6. Select a value from the variable's domain.
7. Check whether the selected value satisfies all constraints with already assigned variables.
8. If valid, assign the value to the variable.
9. Recursively assign values to the remaining variables.
10. If no valid value is found, remove the current assignment and backtrack.
11. Continue until all variables are assigned or no solution exists.
12. Display the solution if found.
13. Stop.
Example – Map Colouring:
- Variables: A, B, C, D
- Domain: Red, Green, Blue
- Constraint: Adjacent regions must have different colours.

Practical 7: AI-Based SRS / User Story / Documentation Generator
Aim: To develop a Python application using an AI API that generates SRS documents, user stories or software documentation.
Algorithm
1. Start.
2. Import the required Python libraries.
3. Configure and initialize the AI API.
4. Accept the software project description from the user.
5. Validate the input to ensure it is not empty.
6. Select the required output type (SRS, user stories or documentation).
7. Prepare a suitable prompt containing the project details and output requirements.
8. Send the prompt to the AI API.
9. Receive and process the AI-generated response.
10. Display the generated document to the user.
11. Allow the user to save or export the generated output.
12. Handle API errors or invalid inputs.
13. Stop.
Expected Output: An AI-generated SRS, user story set or software documentation based on the user-provided project description.

Practical 8: AI Code Generator and Code Review Application
Aim: To develop a Python application that generates source code and performs code review using an AI API.
Algorithm
1. Start.
2. Import the required Python libraries.
3. Initialize and configure the AI API.
4. Accept a programming task or requirement from the user.
5. Validate the input.
6. Prepare a prompt requesting code generation.
7. Send the prompt to the AI API.
8. Receive and display the generated source code.
9. Accept the generated code or user-provided code for review.
10. Prepare a code-review prompt to check bugs, readability, security and performance.
11. Send the code-review prompt to the AI API.
12. Receive the review response.
13. Display the identified issues and suggested improvements.
14. Allow the user to save the generated code and review.
15. Handle errors and stop.
Expected Output: Generated source code along with AI-based review, identified issues and improvement suggestions.


Practical 9: AI-Based Unit Test Generator and Bug Detector
Aim: To develop a Python application using an AI API for generating unit test cases and detecting bugs in Python programs.
Algorithm
1. Start.
2. Import the required Python libraries.
3. Initialize the AI API.
4. Accept Python source code from the user.
5. Validate the entered code.
6. Prepare a prompt requesting unit test case generation.
7. Send the source code and prompt to the AI API.
8. Receive the generated unit test cases.
9. Display the test cases to the user.
10. Prepare a second prompt requesting bug detection and code analysis.
11. Send the source code to the AI API for analysis.
12. Receive the identified bugs, possible causes and suggested corrections.
13. Display the bug report and recommendations.
14. Allow the user to save the generated tests and report.
15. Handle API errors.
16. Stop.
Expected Output: Generated unit test cases and an AI-based bug report with suggestions for fixing the source code.

Practical 10: Mini Project – AI-Assisted Software Engineering Tool Using Streamlit
Aim: To develop a Python-based AI-assisted Software Engineering tool using Streamlit and an AI API.

Possible mini-projects include:
- AI Requirement Analyzer
- AI Code Generator
- AI Documentation Generator
- AI Test Case Generator
Algorithm
1. Start.
2. Import Streamlit and required Python libraries.
3. Initialize the AI API and configure the API key securely.
4. Create the Streamlit application interface.
5. Display the project title and description.
6. Provide input fields for the user to enter requirements, source code or project information.
7. Allow the user to select an AI-assisted task.
8. Validate the user input.
9. Generate a suitable prompt according to the selected task.
10. Send the prompt and user input to the AI API.
11. Receive and process the AI-generated result.
12. Display the result on the Streamlit interface.
13. Provide an option to download or save the generated output.
14. Handle API errors, invalid inputs and network failures.
15. Stop.
