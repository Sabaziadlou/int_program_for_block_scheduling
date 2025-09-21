# Integer Programming for Block Scheduling

## Overview
This project describes an **Integer Programming (IP) formulation** for block scheduling in schools. 
It assigns students to courses across time blocks while respecting scheduling constraints and class size limits.

## Problem Setup
- **Blocks**: A, C, D, E, F, G
- **Students**
- **Courses**: e.g., PE7, Algebra 1
- **Departments**

### Decision Variables
- `x[c,b] = 1` if course c is in block b.
- `y[s,c,b] = 1` if student s takes course c in block b.

### Constraints
1. Students only assigned to scheduled courses.
2. Each student attends exactly one course per block.
3. Students must take all required courses.
4. Some courses restricted from certain blocks.
5. Limit on how many times a course can be scheduled.
6. Class size hard limits.

### Objective
Minimize deviation from target class size for balanced scheduling.

## Usage
- Adapt student, course, and block data
- Solve using an IP solver (e.g., Gurobi, CPLEX, OR-Tools)

## Future Work
- Add sample data
- Provide Python/PuLP implementation
