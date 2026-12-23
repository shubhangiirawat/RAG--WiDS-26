# WiDS 2026 – RAG Project Submissions

- **Name:** Yashita Prakash
- **Roll Number:** 26B2298

> **Status:** This README covers **Week 1 only**. It will be updated as the later weeks of the project are completed.

## Week 1: Python, NumPy and Basics of LLMs

Notebook: [Week1-Assignment.ipynb](week-1/Week1-Assignment.ipynb)

### Assignment Details

- **Exercise 1:** A text analyzer that cleans a text and finds its total words, unique words and longest word. Tested on the given text and three more.
- **Exercise 2:** NumPy operations on the given 3×3 matrices A and B (sum, products, transpose, determinant, row and column sums). A third matrix C was added to compare the results.
- **Exercise 3:** A small pipeline that turns two rounds of campus feedback into keyword-count matrices and compares them using NumPy.
- **Exercise 4:** Written answers on how LLMs work and how to use one for a college helpdesk.
- **Exercise 5:** Written answers on using Generative AI to plan a college festival.

### Key Learnings (Week 1)

- Cleaning text in Python and using functions to avoid repeating code.
- The difference between element-wise multiplication (`*`) and matrix multiplication (`@`) in NumPy.
- How text can be turned into numbers by counting keywords, so that it can be analysed.
- How an LLM is trained, and how it uses tokens and embeddings to generate an answer one step at a time.
- Why LLMs can give wrong answers (hallucination), and how giving them the right documents (RAG) can help.

### Challenges Faced (Week 1)

- **"Wi-Fi" as a keyword:** It had to match the keyword `wifi`. Removing the hyphen, instead of replacing it with a space, solved this.
- **Determinant of 0:** The determinants of A and B came out as 0, which looked like a mistake. It is correct, because column 1 + column 3 = 2 × column 2 in both matrices.
- **Extra feedback entries:** Adding more entries makes the combined matrix non-square, so it has no determinant. A check was added so that the code does not crash.
- **Git and GitHub:** Setting up Git, a separate branch and the required folder structure for the first time.
