# Attendees
- Chi Hui
- Joe

# Updates
- Joe spent some time re-analyzing the single objective policies
- The speed overage policy in most cases was performing worse than the queue policy when evaluated against the g1 metric
  - Meaning if we're trying to learn to obey the g1 constraint, the speed overage policy actually wasn't helping us
  - The exception to this was the the speed overage model with bounds of 1.0/13.89 
    - This policy performed better than the queue policy according to g1 but it actually was producing gridlock (many stopped cars)
- Goal was to find a new single objective policy that did not completely stop cars but had a conflicting objective to the queue policy
- Found that "avg speed limit 7" policy accomplished this goal
  - `SL = 7`
  - `R(s) = - (avg_speed - SL) if avg_speed > SL`
  - `R(s) = - (SL - avg_speed) if avg_speed <= SL`
  - `R(s) = 0 else`
  - Performed better than queue policy according to the g1 metric (now defined as the reward used by the avg speed limit 7 policy)
  - Performed worse than the queue policy according to the g2 metric (stopped cars) but STILL ALLOWS CARS THROUGH THE SYSTEM


# Next Steps
