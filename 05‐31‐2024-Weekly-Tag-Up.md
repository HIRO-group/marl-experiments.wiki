# Attendees
- Joe
- Chi Hui

# Updates
- Read some papers
  - Interesting work we could do with zero-shot coordination & policy ensemble (PECAN)
- Zero shot coordination typically involves human player
  - But also relevant in self-driving car situation (e.g. Tesla cars meeting Waymo cars)
  - Potentially also relevant in space applications? 
- Typically just one ego agent and one human
  - Goal is to train multiple ego agents to coordinate with multiple humans
  - Chi Hui's other project is doing this with existing methods (self play, PECAN, etc.)
    - Uses Ind-PPO
- Self play
  - In IPPO, each agent trained independently so each agent views the "human player" as a unique
  - In MAPPO, all agents view human player the same
- Ideas for traffic control
  - What if a new intersection is added to a previously-trained city?
    - Could either be a trained or untrained intersection
  - It would be zero-shot for the trained city

# Next Steps
- Continue literature review of multi-agent zero shot coordination



