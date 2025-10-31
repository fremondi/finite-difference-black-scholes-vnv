## General References

The theoretical background, figures, and problem formulations in all questions are based on material covered in the **Computational Methods (CM) module lectures and exercises notebooks** provided at Imperial College London.  
No direct code or text was copied from these resources; they were used solely as conceptual and methodological guidance.


## Generative AI Usage Log

### Overview
No use of AI tools was made in Question 1 and Question 2.  
For Question 3 (Black–Scholes PDE implementation and verification), I used OpenAI’s ChatGPT (GPT-5) to clarify numerical analysis concepts, debug code behaviour, and refine explanatory text. All code was written and validated by me; the AI was used mainly to assist in the documentation and explanation of results.

---

### Entry 1
**Tool Used:** ChatGPT (GPT-5, OpenAI)  
**Question/Context:** Q3.1.2 — Code Verification (Spatial Convergence and Discretisation Tests)  
**Prompt/Process:**  
> “Explain how to demonstrate second-order spatial convergence for a Black–Scholes PDE using a Forward–Euler scheme with central differences. Help me describe this clearly in markdown with LaTeX.”  
**How I Used the Output:**  
Used the response as a basis for writing the markdown section on code verification and spatial accuracy, adjusting the text and notation to match my implementation and numerical results.

---

### Entry 2
**Tool Used:** ChatGPT (GPT-5, OpenAI)  
**Question/Context:** Q3.1.3 — Solution Verification and CFL Stability Derivation  
**Prompt/Process:**  
> “Show step-by-step how to derive the CFL-type time-step restriction for the Black–Scholes PDE from the Forward–Euler stability condition, combining diffusion and advection terms.”  
**How I Used the Output:**  
Adapted the step-by-step derivation to produce the theoretical background section on explicit stability and the CFL constraint, verifying the algebra independently.

---

### Entry 3
**Tool Used:** ChatGPT (GPT-5, OpenAI)  
**Question/Context:** Q3.1.4 — Failure Demonstration and Sensitivity Tests  
**Prompt/Process:**  
> “Help me design a small failure test where the explicit scheme violates the CFL condition and explain why it diverges. Then suggest short markdown text to describe the failure results.”  
**How I Used the Output:**  
Used the conceptual explanation to motivate a sensitivity test varying the safety factor below the CFL limit. I implemented and interpreted the instability behaviour independently.

---

### Entry 4
**Tool Used:** ChatGPT (GPT-5, OpenAI)  
**Question/Context:** Q3.1.5 — Interpretation of Accuracy, Efficiency, and Stability  
**Prompt/Process:**  
> “Write a short markdown section explaining what accuracy, efficiency, and stability mean in the context of the Black–Scholes Forward–Euler scheme.”  
**How I Used the Output:**  
Adapted the text to fit my numerical results, removing unverified claims (e.g., first-order temporal convergence) and aligning terminology with my final report.

---

### Entry 5
**Tool Used:** ChatGPT (GPT-5, OpenAI)  
**Question/Context:** Financial Sensitivity Tests Section  
**Prompt/Process:**  
> “Provide a concise markdown paragraph describing how to verify financial consistency by checking monotonicity in $\sigma$, $K$, $r$, and $T$.”  
**How I Used the Output:**  
Used the markdown structure and mathematical expressions provided to format the final description accompanying my sensitivity tests.
