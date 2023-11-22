# Attendees
- Joe
- Chihui

# Updates
- Reran 9-agent experiment with new lambda learning rate of `n=0.1`
![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/2acfa044-38c1-469e-b10a-7efcb070aa07)
![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/8c5b5f7c-3b4f-4acf-968c-1b1bd1faf918)
- Online G1/G2 returns are similar to last time
  - Results from AAMAS paper are the same (maybe even better)
    - Recall that for this experiment, we just copied the 4-agent policies to the 9-agent env (no training)
![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/6da19630-d09e-4c20-8082-40e09140a47e)
![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/83c09276-7da1-409a-a95a-58f20808c9a0)


![image](https://github.com/HIRO-group/marl-experiments/assets/30246422/05a0f707-abd5-4fe1-a4cf-2034dd90d9ae)
- Lambda fluctuates wildly sometimes
  - This indicates that learning rate is probably too high
  - Should rerun experiment with slightly lower rate `n=0.01`


# AAMAS Updates
- Rebuttal should be received by Thurs 11/30
- 2 kinds of rebuttals
  - One is answer/respond
  - One is back and forth
  - Try to have first response returned by Fri 12/1 (and draft to Alessandro)
  - May need to have 9-agent experiment done for rebuttal
    - Try to have parameter sharing implemented by then so we can run this experiment