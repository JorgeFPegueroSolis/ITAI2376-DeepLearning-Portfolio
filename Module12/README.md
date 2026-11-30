# Module 12: Agent Planning and Orchestration

## What this module taught
- **Why planning matters:** it turns reactive agents into proactive problem-solvers.
- **Planning paradigms:** classical planning (STRIPS, PDDL, Hierarchical Task Networks), probabilistic and neural planning.
- **Techniques:** task decomposition, goal-oriented planning (working backward from the goal), hierarchical planning and neural-symbolic planning.
- **Adaptation:** replanning, conditional plans, monitoring, failure detection and recovery.
- **Orchestration:** planning decides *what* to do; orchestration coordinates *how* the work is executed. Behavior trees are one way to control decisions.
- **Planning under uncertainty.**
- **Agent memory systems:** working memory, knowledge consolidation, retrieval and memory-augmented planning.
- **Case study:** an LLM-based planner, plus ethical considerations.

## What I learned
- Complex goals only become manageable when they are broken into subtasks, and good agents need to revise their plan when something fails.
- Memory is part of planning: an agent that can't remember or retrieve past experience can't plan well over long tasks.
- Readings: articles on agent planning, building agents with long-term (semantic) memory, and the types of memory in agentic AI.

## Assignments
None graded this module. These ideas fed into the design of my capstone agent (a step limit, a source-checking step and a learned preference memory).
