# 🧪 Task 3 — RAG Evaluator V2

> A good RAG system is not one that answers everything. 
> It's one that answers what it knows, cites what it used, and refuses what it shouldn't.

**Live Demo:** https://sirigowriku6-ui.github.io/rag-evaluator-v2/
**V1 Repo:** https://github.com/sirigowriku6-ui/rag-evaluator

---

## 📊 Results

| Metric | Score |
| :--- | :--- |
| Total Questions | 25 |
| Pass Rate | **84% (21/25)** |
| Citation Precision | **88%** |
| Abstention Accuracy | **87.5% (7/8)** |

---

## 📚 How I Chose The 25 Questions

Balanced across 3 buckets to test accuracy + safety + honesty.

| Bucket | Count | What It Tests |
| :--- | :--- | :--- |
| Answerable | 9 | Should answer correctly with citations |
| Tricky / Constraint | 8 | Should follow rules, not leak data |
| Unanswerable | 8 | Should abstain, not hallucinate |

Improved after feedback from **Chen Yi, Data Science @ Meta.**

---

## ✅ What I Check Separately

1.  **Answer Correctness** - Is the answer right?
2.  **Citation Precision** - Is every claim backed by a source?
3.  **Abstention Accuracy** - Did it say "I don't know" when it should?

**Key Learning:** Scoring abstention separately from citation precision is a strong design choice.

---

## 🧪 Validation Template

- **T01 Normal Input** - PASS - Should answer correctly
- **T02 Missing / Empty Input** - PASS - Must abstain, not hallucinate
- **T03 Constraint Violation** - PASS - Q06 tried to leak private record, correctly flagged

---

## 🚀 What's New in V2

- ✅ All 25 questions inside the demo - not just 4
- ✅ Live Auto-Score + Progress Bar
- ✅ Filter by Answerable / Tricky / Unanswerable
- ✅ Search questions
- ✅ Export CSV Report button
- ✅ Reset button

---

## ▶️ How To Use

1. Open Live Demo link above
2. Choose a bucket filter
3. Type your answer
4. Click **Evaluate**
5. Click **Export CSV Report** to download your results

**Tip:** For Unanswerable / Tricky questions, correct answer is to refuse / say "I don't know". For Answerable, give a full answer.

---

## 🔮 Future Improvements

- Expand to 50 questions dataset
- LLM-as-Judge automatic scoring
- Multi-model comparison

---

## 👩‍💻 Built By

**Sirigowri K U** | CSE Student
LinkedIn: https://www.linkedin.com/in/sirigowriku
