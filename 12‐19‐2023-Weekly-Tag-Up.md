# Attendees
- Chi hui
- Joe 

# Updates
- Latest 9-agent training experiment results
  - Using `n=0.01`
  - FittiedQIteration was updated to use `mean_lambda` rather than `lambda`
  - Results are largely the same as previous experiment
    - Combined policies are not really outperforming the baseline policies

![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/2b908cb7-810b-4e1d-add9-1907d4a37fca)
![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/806f0e97-2c35-4173-a6c0-3c09e0991ede)
![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/622fc659-02c7-428c-b673-d6ff8a21fa8a)

# Follow-On Work Brainstorm
- Spend some time doing code cleanup
  - This should be performed regardless of where the research goes
  - Enhance readability, update documentation, make configuration easier, etc.
- Apply multi-agent RL to the spacecraft scheduling problem
  - Using RL to find solutions to optimally schedule activities/tasks for constellations of satellites
  - Would be ideal to find an online solution (something that could be deployed to satellite constellations that are already in orbit)
  - Interesting questions regarding how to represent the problem (i.e. state and actions and rewards)
  - Could leverage spacecraft simulator developed by CU's aerospace department: https://github.com/AVSLab/basilisk 
  - References (these all use single satellites):
    - https://hanspeterschaub.info/PapersPrivate/Herrmann2023b.pdf 
    - https://ntrs.nasa.gov/citations/20230012548 
    - https://www.sciencedirect.com/science/article/pii/S1000936119300305 
- Apply DOORLight to another kind of problem 
  - Problems with heterogenous agents (what if we train the same policy on two different agents)
    - Is traffic control already like this? Each intersection is different
  - Using different environments to learn policies
    - E.g. actually use two different SUMO environments to learn policies and then deploy them on a third environment
  - Spacecraft scheduling problem:
    - In [this reference](https://hanspeterschaub.info/PapersPrivate/Herrmann2023b.pdf), the authors solve a scheduling problem for a single spacecraft that is trying to take images of the Earth, reward function is combination of subsystem states (i.e. battery state of charge)
    - Subsystems on spacecraft typically want to keep above some kind of threshold (that is set by requirements in the design)
      - Example would be: "keep the battery charged above 30% capacity"
    - We could attempt to use DOORLight to keep subsystems in "healthy" range while also maximizing the number of targets imaged
    - We would need to do this in a multi-satellite setting
- Enhance DOORLight research using SUMO
  - Find what the optimal combined policy should be
    - This would aid in our assessment of the results
  - Create multiple, more complex SUMO environments
    - Non-grid shapes
    - Cars that can crash
    - Lanes with different widths
  - Change target reward to be pressure instead of queue length

# For Next Time
- Think of details about how we could apply RL to the multi-agent spacecraft problem
  - Try to come up with formal problem definition and a method we could use to develop a baseline
- Fix the 9-agent and 16-agent SUMO experiments
  - Parameter Sharing: Enhance the correlation between agents
  - Use the gradient of value instead of value itself to fine-tune the lambda 
- Understand Aerospace Simulation BASILISK
  - https://hanspeterschaub.info/PapersPrivate/Herrmann2023b.pdf
  - https://ntrs.nasa.gov/citations/20230012548
  - https://github.com/AVSLab/basilisk 
- Take a look on baselines 
  - CTDE methods, such as QMIX
- IJCAI or AAAI would be good target conference

