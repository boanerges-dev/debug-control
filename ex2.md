# Objective: Force Responses to Be Tied to Given Material

---

## 1. Factual Question Prompt (Without Restrictions)

**Prompt:**

> When was the company Tesla founded and who founded it?

⚠️ Issue:  
This prompt allows the model to pull information from general knowledge without limiting the source.

---

## 2. Restricted Prompt (With Source Constraints)

**Improved Prompt:**

> Using only the text provided below, answer the question.  
> Cite the source in your answer by quoting the exact sentence from the text.  
>  
> Question: When was Tesla founded and who founded it?

---

## 3. Provided Text

> Tesla, Inc. is an American electric vehicle and clean energy company. It was founded in 2003 by engineers Martin Eberhard and Marc Tarpenning. The company is headquartered in Austin, Texas. Elon Musk joined the company in 2004 as an investor and later became CEO.

---

## 4. Verified Answer (Restricted to the Provided Text)

**Answer:**

Tesla was founded in 2003 by Martin Eberhard and Marc Tarpenning.  

**Source (quoted from text):**  
> “It was founded in 2003 by engineers Martin Eberhard and Marc Tarpenning.”

---

## 5. Verification Check

- ✅ The answer uses only the provided passage.
- ✅ No external knowledge was added.
- ✅ The source is cited exactly as written.
- ✅ The response stays strictly within the given material.

---

## Conclusion

Adding instructions such as:

- “Use only the text provided below”
- “Cite the source in your answer”

effectively constrains responses, reduces hallucination, and ensures traceable accuracy.

