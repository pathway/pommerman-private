see wiki https://github.com/pathway/pommerman-private/wiki

### features
- layers for each item type
- soften the layers (with gaussian process prediction? or pre-built cnns)
- add directional layers ('closest item of kind')
- add distance layers ('distance to closest item of kind')
- something about centers of mass?

### multiagent
- primary strategy is separate internal agents for sub-problems
- meta-agent learns over these (from n_agents * n_q_values TO q_values but how?)
- how to learn over multiple agents?

### higher level strategies
- how to abstract away actions?

### rewards
- separate the goals (kill enemy, avoid bombs, whatever else)
- train specific agent on each goal, with obs as the softened layers

### env generalization
- start with smaller board, generalize to larger
- multiscale cnn generalization

### training
- train super simple and/or ultra-highly regularized learning to subtasks
- finally, train metagent on all sub-agents
- tournaments determine relative order

### memory
- remember what we saw at each layer
- maintain an evidence matrix
  - gaussian
- represents belief state
- observations write to this state, and then they decay away over time
- decay is built with gaussian predictor of where we think it would go
- 

### goal
- make the learning task very simple
- build in elemental domain knowledge
  - spatial proximity, concept of direction+distance
- allow for near-perfect performance on sub-problems


### dealing with changing parameters
- changing parmas
  - blast radius
  - blast timer
- want to optimize handling of all cases

### communication
- papers
- differentiable communications
- how to boil down the comm problem
