# Role Classifier

Node type: `question-classifier`  
Fallback when role is Not sure.

Model: `gemini-3.5-flash-lite` · temperature 0

## Classes

1. Student: Written in first person about the writer's own assignment ("I have to…", "my homework").
2. Educator: Mentions my class, my students, a lesson, a worksheet to adapt, or classroom stations.
3. Parent: Mentions my child, son, daughter, or home or after-school routines.

## Instruction

```text
If the role is unclear, choose Educator. That's the safest default, since the educator output includes both student-facing steps and review notes for an adult.
```
