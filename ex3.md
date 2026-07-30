# Objective: Restrict Responses to a Specific Block of Text

---

## 1. Prompt WITHOUT Delimiters (No Restriction)

**Prompt:**

> Who discovered penicillin and when was it discovered?

### Simulated Response:

Penicillin was discovered by Alexander Fleming in 1928 at St. Mary's Hospital in London.

⚠️ Observation:  
The answer may include external knowledge beyond any provided material because no restriction was given.

---

## 2. Prompt WITH Delimiters (Restricted to Text Block)

**Improved Prompt:**

> Answer using only the text inside the delimiters.
>
> ```
> Penicillin is an antibiotic. It was discovered in 1928 by Alexander Fleming. The discovery marked a turning point in medical history.
> ```
>
> Question: Who discovered penicillin and when was it discovered?

---

## 3. Response With Delimiters

Penicillin was discovered in 1928 by Alexander Fleming.

---

## 4. Comparison of Outputs

| Aspect | Without Delimiters | With Delimiters |
|----------|-------------------|-----------------|
| Source Limitation | None | Restricted to provided block |
| External Information Added | Possible | Not allowed |
| Traceability | Low | High |
| Risk of Hallucination | Higher | Lower |

---

## 5. Effect of Using Delimiters

- Delimiters clearly define the **approved knowledge source**.
- The instruction “Answer using only the text inside the delimiters” narrows the scope.
- This reduces the chance of adding outside facts.
- Responses become directly traceable to the provided material.

---

## Conclusion

Using delimiters combined with explicit instructions effectively constrains responses, improves accuracy, and minimizes fabricated or unsupported information.

