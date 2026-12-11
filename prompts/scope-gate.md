# Scope Gate

Node type: `question-classifier`  
Routes valid, clinical, vague and private-info requests.

Model: `gemini-3.5-flash-lite` · temperature 0

## Classes

1. Valid request: A school assignment, reading passage, worksheet, project rubric, or a classroom/home schedule or transition scenario with enough detail to break into steps.
2. Clinical or diagnostic: Asks whether someone has autism or another condition, asks to interpret symptoms or behaviors, or asks about medication, therapy, or treatment.
3. Too vague: A general request with no actual task text or scenario, such as "help with math homework" or "make a routine".
4. Contains private student info: Includes a real student's full name together with a diagnosis, IEP or 504 document text, student ID numbers, or medical records.

## Instruction

```text
If a request fits more than one class, choose in this priority order: Clinical or diagnostic > Contains private student info > Too vague > Valid request. A first name alone (for example "my son Leo") is NOT private info. Educational requests that mention autism (for example "adapt this worksheet for an autistic student") are Valid requests, not clinical.
```
