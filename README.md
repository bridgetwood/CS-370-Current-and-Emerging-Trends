# CS-370: Current and Emerging Trends in Computer Science

## Project Two: Pirate Intelligent Agent

### What code were you given? What code did you create yourself?

For Project Two, I worked on developing a pirate intelligent agent that uses reinforcement learning and neural networks to navigate a maze and locate treasure. I was provided with a starter Jupyter Notebook, the TreasureMaze.py class that defines the game environment, and the GameExperience.py class that stores experiences for replay. The starter notebook also included the maze, neural network model, helper functions, and a skeleton for the qtrain() function. My main contribution was completing the deep Q-learning training loop. I implemented action selection using exploration and exploitation, stored the agent's experiences, trained the model on replayed experiences, updated the target network, and adjusted the exploration rate over time. In my recorded training run, the agent reached a 100% recent win rate at epoch 498, and the final completion check returned True. This project helped me understand how intelligent agents can improve their decisions through trial and error rather than relying entirely on predetermined instructions.

### What do computer scientists do and why does it matter?

Computer scientists use technology, algorithms, and computational thinking to develop solutions to real-world problems. Their work is important because technology plays a significant role in many industries, including healthcare, education, business, and cybersecurity. Throughout this course, I learned how artificial intelligence and machine learning can be used to improve efficiency, automate tasks, and support decision-making. Computer scientists must also consider how their solutions impact individuals, organizations, and society.

### How do I approach a problem as a computer scientist?

As a computer scientist, I approach problems by first identifying the problem and understanding its requirements. I then break the problem into smaller, more manageable tasks, research possible solutions, and determine which approach would be most effective. During development, I test my code, identify errors, and make improvements as needed. This course helped me understand the importance of experimenting with different approaches and learning from unsuccessful attempts. Working with reinforcement learning also showed me how continuous feedback and adjustments can improve the performance of an intelligent system.

### What are my ethical responsibilities to the end user and the organization?

My ethical responsibilities as a computer scientist include protecting user privacy, maintaining data security, reducing bias, and ensuring that the systems I develop are reliable and safe. I also have a responsibility to be transparent about the capabilities and limitations of technology, especially when working with artificial intelligence. When developing solutions for an organization, it is important to follow ethical standards, maintain confidentiality, and consider the potential consequences of the technology being implemented. One of my biggest takeaways from this course is that artificial intelligence should be used to support human decision-making rather than replace it. As a future computer science professional, I want to develop solutions that are not only effective but also responsible, accessible, and beneficial to the people using them.

## Portfolio Artifact

- [Pirate Intelligent Agent Jupyter Notebook](Bridget_Wood_TreasureHuntGame.ipynb)

The notebook was reconstructed from the submitted HTML export, preserving the code cells and recorded outputs. To rerun the project, the course-provided TreasureMaze.py, GameExperience.py, and requirements.txt files are needed; these supporting files were not included in the export. The recorded results are from the original run, not a new execution.
