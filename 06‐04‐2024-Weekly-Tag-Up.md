# Attendees
- Joe
- Chi Hui

# Updates
- sumo-rl currently uses local rewards and observations
- Zero shot traffic control application
  - New agents added to a trained "neighborhood"
  - What happens if the rule at a single agent is changed suddenly after training?
    - This would be zero-shot for the remaining neighborhood but not zero-shot for the changed agent
![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/5685aa79-8e16-4cd4-88be-85a7719fa613)

- Exploiters
  - Another common method in zero-shot coordination
  - Introduce an agent that tries to beat self

- Other research project
  - Round robin multi-agent learning
    - Periodically change when agents are learning
      - Every x iterations, the "learning" agent changes
    - Decentralized agents can align their objectives 
      - Only tested in game
      - Would be interesting to test in traffic
    - Learning is more stationary
      - Limits the experiences that later agents are exposed to
  - State based learning
    - Q(s,s') instead of s,a
    - State space typically much larger than action space
      - Solved for discrete settings
    - Only tried on discrete state space
      - Need to solve the dimensionality problem in continuous setting
  - HAHA
    - Could be applied to multi-agent setting
      - Multiple managers working together to collaborate
      - 2 neighborhoods next to each other
        - Each one managed by a single "manager"
        - Each intersection is a "worker"

# Next Steps
- Continue literature review/brainstorm
- Continue code cleanup