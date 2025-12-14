# CS 370 Project Two: Pirate Intelligent Agent (Deep Q-Learning)

## Project Summary
This repository contains my Jupyter Notebook implementation of a pirate intelligent agent that learns to navigate a maze to reach a treasure using deep reinforcement learning. The goal is to train an agent that can consistently find the treasure from different starting positions by balancing exploration and exploitation, learning from rewards, and improving over time.

---

## Briefly explain the work I did on this project
### What code was I given?
I was provided with starter code that defined the game environment and supporting components, including:
- A maze environment that controls rules, valid actions, state representation, rewards, and terminal conditions (win/lose).
- An experience replay class that stores transitions and prepares training batches.
- Helper functions for checking whether the agent can consistently solve the maze (for example, validating success from all valid start cells).
- A partially completed training function (`qtrain`) with a clearly marked section where my implementation had to be added.

### What code did I create myself?
I wrote the deep Q-learning training loop inside the required `#START_HERE` section. My implementation:
- Resets the environment from a randomly selected valid starting cell each epoch.
- Uses an epsilon-greedy strategy to balance exploration and exploitation.
- Collects transitions during each episode and stores them in experience replay memory.
- Trains the neural network using replay batches produced by the provided experience replay code.
- Periodically syncs a target network to stabilize training.
- Tracks win history and win rate over a sliding window, decays epsilon over time, and stops early when the agent consistently solves the maze using the provided completion check.

---

## Connect my learning from this course to the larger field of computer science
### What do computer scientists do and why does it matter?
Computer scientists solve problems by designing systems that can store information, make decisions, and scale reliably. This matters because software increasingly runs the real world: logistics, healthcare, finance, transportation, and communication. In this course, reinforcement learning showed how software can learn from feedback instead of relying only on hand-written rules, which is important for complex problems where the best strategy is not obvious upfront.

### How do I approach a problem as a computer scientist?
I start by turning the problem into a clear model:
- Define what the system can observe (state).
- Define what it can do (actions).
- Define what good looks like (reward and success criteria).
Then I choose an approach that fits those constraints. For this project, deep Q-learning made sense because the agent needed to learn a policy through trial and error, and a neural network was used to approximate the Q-function instead of relying on a large table. I also focus on making the solution testable and maintainable by using clear structure, simple comments, and validation checks (like confirming the agent can solve the maze from every start cell rather than relying on a single lucky run).

### What are my ethical responsibilities to the end user and the organization?
My responsibility is to build systems that are safe, reliable, and aligned with the goals of the user and the organization. For reinforcement learning systems specifically, that means:
- Avoiding reward hacking where the agent learns unintended behavior that maximizes reward but violates the real goal.
- Validating performance across scenarios, not just the training environment or one starting condition.
- Being transparent about limitations, such as cases where the model may fail or behave unpredictably.
- Protecting the organization by writing maintainable code, documenting key decisions, and ensuring the system can be audited and improved over time.

