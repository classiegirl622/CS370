# CS370
Portfolio Submission
CS 370: Pirate Intelligent Agent

Project Overview

For this project, I developed the intelligent-agent portion of a treasure hunt game. The goal was to train a pirate agent to navigate an 8-by-8 maze and reach the treasure in the lower-right corner. I used deep Q-learning, a form of reinforcement learning that combines Q-learning with a neural network, so the pirate could learn an effective path through repeated interaction with the environment.

What Code Was I Given, and What Code Did I Create?

I was given a starter Jupyter Notebook and two supporting Python classes. TreasureMaze.py defined the maze environment, including the pirate's current state, valid movements, rewards, penalties, and win or loss conditions. GameExperience.py provided the experience-replay structure used to store and sample the agent's previous state transitions. The starter notebook also contained the maze, neural-network setup, visualization functions, gameplay and completion-check functions, training parameters, and a skeleton of the qtrain() function.

I completed the deep Q-learning implementation in qtrain(). My code resets the pirate at a randomly selected open cell, observes the current state, identifies valid actions, and uses an epsilon-greedy strategy to balance exploration with exploitation. After each action, it records the previous state, selected action, reward, next state, and terminal status in replay memory. It then samples batches of experiences and trains the neural network to improve its predicted Q-values.

I also implemented a separate target network and synchronized its weights with the online network every 25 epochs to make training more stable. The model processed 64 flattened maze cells through two 64-unit hidden layers and produced four Q-values corresponding to left, up, right, and down. The training used a replay-memory capacity of 512 experiences, batches of 32, the Adam optimizer, and mean squared error loss. Exploration began at 1.0, decayed by 0.995, and retained a minimum value of 0.05.

During testing, the agent reached a rolling win rate of 1.000 during several epochs. Training ended at epoch 315 with a final recent win rate of 0.969 after the completion check verified that the learned policy could reach the treasure from every valid starting cell. This check was important because a temporary 100% rolling win rate alone would not prove that the agent had learned a reliable solution for the entire maze.

What Do Computer Scientists Do, and Why Does It Matter?

Computer scientists analyze problems and design computational solutions using software, algorithms, data, and intelligent systems. Their work is not limited to writing code. They determine requirements, divide complicated problems into manageable components, compare possible solutions, test their results, and improve systems based on evidence. This work matters because computer systems influence nearly every area of modern life, including healthcare, finance, transportation, education, communication, business, and entertainment.

This project demonstrated how computer scientists can create a system that learns from experience instead of receiving an explicitly programmed answer for every possible situation. The same reinforcement-learning concepts used by the pirate agent can support applications such as robotics, autonomous navigation, resource allocation, logistics, and game development. These systems can solve problems that would be difficult to handle with a fixed list of rules, but their success still depends on careful human design and evaluation.

How Do I Approach a Problem as a Computer Scientist?

I approach a problem by first identifying the goal, constraints, available inputs, and expected outputs. I then break the larger problem into smaller parts that can be understood, implemented, and tested separately. In this project, I studied how the maze represented states, which actions were available to the pirate, how the reward system evaluated those actions, and how experiences were converted into training data for the neural network. Understanding how these components interacted allowed me to complete the training algorithm without treating the project as one large and overwhelming task.

I also learned to use experimentation and measurable results when refining a solution. Reinforcement learning requires adjustments to values such as the exploration rate, replay-memory size, batch size, discount factor, and target-network update frequency. I monitored the loss, step count, win count, win rate, and exploration rate during training. I then used the completion check to test the agent from every valid starting position. This process reinforced a problem-solving method I can use in future projects: understand the system, implement one component at a time, test it, examine the evidence, and revise the solution when necessary.

What Are My Ethical Responsibilities to the End User and the Organization?

As a computer scientist, I have an ethical responsibility to create systems that are safe, reliable, fair, transparent, and respectful of their users. I should clearly communicate what a system is designed to do, how its results should be interpreted, and what limitations it may have. I must also test software under more than ideal conditions instead of assuming that one successful result proves that the system will always work. In this project, that responsibility was reflected in testing the pirate from every valid starting cell rather than relying only on a high recent win rate.

I also have responsibilities to the organization that owns or deploys the system. These include protecting user and organizational data, following legal and professional standards, documenting design decisions, reporting risks honestly, and avoiding misleading performance claims. Reinforcement-learning systems require special attention because an agent may discover an unintended way to maximize its reward without behaving as its designers expected. For that reason, developers must carefully design reward functions, test for unexpected behavior, and maintain appropriate human oversight when an intelligent system can affect people or important organizational decisions.

Reflection

This project strengthened my understanding of reinforcement learning, neural networks, deep Q-learning, experience replay, target networks, and the balance between exploration and exploitation. At the beginning of the course, I viewed reinforcement learning as a tool that could automatically learn how to solve a problem. I now understand that the quality of an intelligent agent depends heavily on how its environment, actions, rewards, training process, and evaluation criteria are designed.

Completing the pirate intelligent agent also gave me experience reading an existing codebase, connecting multiple program components, debugging a training process, and validating an AI model with meaningful tests. The project demonstrates my ability to apply artificial-intelligence concepts to a functional software problem while considering both technical performance and responsible development.
