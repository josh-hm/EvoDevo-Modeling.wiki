This page is dedicated to discussion methods to validate that the model works as it is intended.

# Procedures to be checked
There are __ main processes of the model that should be checked to determine that it performs properly

1. The generation of agents: Does the generation process create agents with genomes that have roughly a uniform distribution of base-types?

2. The setup process: Given the genomes, do the right number and type of sequences get created?

2. The updating and diffusing processes: Given an agent's gene-sequences --> parts, does the resultant regulatory element concentration match?  Check first that the updating process works, as this is a straight-forward calculation. Then see if the effect of diffusion is right.  Make sure that regulatory elements never get set to a negative value.

3. Parts list: Given an agent's regulatory elements, does the resultant parts list match?

4. Parts list transfer: Does the input that the Bullet Physics code receive match the parts list outputted by the Python code?

5. Built agent: Does the initial conditions of the agent match the information of the parts list?

6. Behavior: Does the same built agent act the same way (result in the same fitness) every time?

7. Selection: Does the selection process choose from the top 50%, and tier reproduction?

8. Noise: Does the resulting hamming distance between child and parent match the error-rate multiplied by the genome length? 