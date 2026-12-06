# Pommerman design notes (NeurIPS 2018)

Design notes by Robin Ranjit Singh Chauhan for Pommitron, his agent for the NeurIPS 2018 Pommerman competition, written in July 2018 before and during development.

- **Agent code:** [pommerman-lab](https://github.com/pathway/pommerman-lab) (branch `freshy`)
- **Write-up and bibliography:** [pommitron](https://github.com/pathway/pommitron)

> **Authorship.** The notes in the wiki and the original planning list below were written by the author in 2018. Only the introductory part of this README, above that list, was written by Claude (an AI assistant) in 2026.

The repository was private until 2026, hence its name. The notes are published unedited.

## The wiki

The notes are in the [wiki](https://github.com/pathway/pommerman-private/wiki/Home), 18 short pages:

| Topic | Pages |
|---|---|
| Observation and state | Observations, Observation Preproc, Partially Observable, Belief State |
| Network design | Agent Network Design, HRL |
| Actions and reward | Actions, Reward, Navigation |
| Training | Curriculum, Marl Cooperative Training, Agent Archetypes, Scalable RL, Infrastructure |
| Team play | Comms |
| Reference | Key Execution Traces, Simple Agent |

## Design ideas and their status in the final agent

| Idea in the notes | Status in the final agent |
|---|---|
| One observation layer per item type | Implemented: 20 layers per frame (Slicetron) |
| Centre the board on the agent | Implemented (Centron) |
| A belief state that retains what was seen under fog | Partial: a 15-frame history (Histron), of which the newest 2 frames are given to the policy; a separate network (Futron) predicts flames |
| A curriculum of simpler environments and weaker opponents | Implemented as training regimes (Cirriculotron) |
| Opponents with fixed traits ("archetypes") | Partial: a pacifist agent and a modified scripted agent (Stimpytron) |
| Sub-agents per goal, with a meta-agent over them | Not used: the submission is one PPO policy; rule-based composition (Compositron) exists but is disabled |
| Learned communication between team-mates | Not implemented |

## Original planning list (2018)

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
