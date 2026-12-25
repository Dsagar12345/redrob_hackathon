# redrob_hackathon

A small matcher for resumes and jobs, written for a hackathon. For each job, it finds the three candidates whose skills fit best.

1. **Clean up the skills:** "Pyhton", "Reacts" and "Node.JS" become `python`, `react` and `nodejs`.
2. **Weigh them with TF-IDF:** a skill that few candidates have counts more than one that many have.
3. **Compare:** the cosine similarity between a candidate's skills and the job's skills gives a score from 0 to 1.

With the ten sample resumes and three sample jobs in the notebook:

| Job | Best | Second | Third |
|---|---|---|---|
| ML Engineer | Arjun Sharma, 0.51 | Karan Mehta, 0.46 | Sneha Patel, 0.34 |
| Backend Engineer | Rahul Gupta, 0.92 | Ananya Krishnan, 0.16 | Deepika Rao, 0.11 |
| Frontend Engineer | Priya Nair, 0.64 | Ananya Krishnan, 0.29 | Aditya Kumar, 0.28 |

It needs nothing but Python. Open [the notebook](redrob_hackathon.ipynb) on GitHub, or [run it in Colab](https://colab.research.google.com/github/Dsagar12345/redrob_hackathon/blob/main/redrob_hackathon.ipynb).

Skills that aren't in the list `SKILL_ALIASES` are left out, and the notebook says which ones.
