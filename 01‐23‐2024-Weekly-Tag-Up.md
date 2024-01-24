# Attendees
- Joe 
- Chihui

# Updates
- Parameter sharing implementation for offline multi-objective learning complete!
- Ran experiments for 9-agent setting
  - Results will be posted in detail on google drive

# Next steps
- Run constraint ratio of 0
  - Show constraints on graph
  - Performance should be below threshold
- Modify lambda update function (if the performance of the ratio=0 experiment is bad, this will have to happen next)
- Come up with a modification for the speed overage reward
  - Potentially log? 
  - Potentially lower bound?
  - Updates here will require us to retrain single objective model
    - IMPORTANT QUESTION: If we change the reward function, should we change how we evaluate the g1 metric as well? Currently it matches the reward definition

# Next week:
- Discuss new reward options
- Potentially add a 3rd constraint (we probably need to review SUMO more for that)
  - Think about something traffic related
    - Collisions?
    - Lane changes?
    - Whatever we decide must also be added to SUMO environment...