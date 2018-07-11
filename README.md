### features
- layers for each item type
- soften the layers (with gaussian process)
- add directional layers ('closest item of kind')
- add distance layers ('distance to closest item of kind')

### multiagent
- primary strategy is separate internal agents for sub-problems
- meta-agent learns over these (from n_agents * n_q_values TO q_values but how?)

### rewards
- separate the goals (kill enemy, avoid bombs, whatever else)
- train specific agent on each goal, with obs as the softened layers

### training
- train super simple and/or ultra-highly regularized learning to subtasks
- start with smaller board, generalize to larger
- finally, train metagent on all sub-agents
  - tournaments determine relative order

### goal
- make the learning task very simple
- build in elemental domain knowledge
  - spatial proximity, concept of direction+distance
- allow for near-perfect performance on sub-problems
