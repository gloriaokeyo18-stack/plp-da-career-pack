# Mock Interview Reflection — Gloria Okeyo

## Session Details
* **Interviewer:** Alex Kariuki (Peer / Data Analytics / Power Learn Project)
* **Date & Time:** 2026-12-12 at 17:10 EAT
* **Duration:** 13 minutes
* **Topics Covered:** Capstone walkthrough (`plp-capstone-c-gloria-okeyo`), SQL joins & aggregations, statistical concepts (mean vs. median, p-values), and STAR behavioural storytelling.
*  **Link:** https://drive.google.com/file/d/1vW415jABwChWNuoEe41ZKsZUlAGzKTpo/view?usp=sharing

---

## What Went Well
* **Structured Problem-Solving:** Walking through my Fetal Health CTG capstone using a clear pipeline narrative (6-dimension data audit $\rightarrow$ 3-table SQLite normalization $\rightarrow$ non-parametric hypothesis testing $\rightarrow$ clinical triage recommendations) kept my explanation concise and business/health-focused.
* **Connecting Technical Concepts to Real Data:** Explaining why I used the **median** and **Kruskal-Wallis / Mann-Whitney U** tests instead of parametric means—citing exact skewness (`4.32` on `prolongued_decelerations`) and p-values ($p < 0.001$)—made my statistical answers concrete rather than textbook-only.
* **Clear SQL Logic:** Articulated the practical difference between `LEFT JOIN` and `INNER JOIN` using a concrete data-completeness audit example.

---

## What I Will Improve
* **Tightening Pacing on STAR Answers:** My first STAR story spent slightly too much time on technical setup (`Situation` and `Action`) before reaching the quantified `Result`; I will aim to keep each STAR response under **90–120 seconds** and lead with the outcome earlier.
* **Verbalizing Edge Cases in SQL & Root-Cause Questions:** When answering the sudden sales drop question, I jumped quickly to channel segmentation; next time, I will explicitly state **data pipeline/ETL verification** as my very first check before analyzing business metrics.
* **Handling Follow-Up Probes Concisely:** Practice pausing for 2 seconds before answering unexpected follow-up questions so my first sentence is a direct takeaway rather than thinking out loud.

---

## Concrete Practice Plan (Next 2 Weeks)

| Focus Area | Concrete Action | Schedule / Target | Success Metric |
| :--- | :--- | :--- | :--- |
| **1. STAR Story Pacing** | Record myself answering 3 behavioural questions using a timer, trimming setup context so `Situation + Task` stays under 30 seconds. | `3x per week` (Mon/Wed/Fri, 15 mins) | Every STAR answer delivered clearly in **90–120 seconds** with quantified results. |
| **2. Live SQL & Data Drills** | Complete timed SQL problems covering `LEFT JOIN`, `GROUP BY ... HAVING`, `CASE WHEN`, and window functions (`RANK`, `ROW_NUMBER`) without syntax lookups. | `4 sessions` over 10 days (30 mins each) | Solve **8/10** medium SQL queries accurately within 10 minutes each. |
| **3. Business Case Root-Cause Framework** | Practice 3 structured metric-drop scenarios (e.g., drop in conversion, retention, or clinic bookings) using a 5-step checklist (`ETL check -> Scope -> Segmentation -> Drivers -> Action`). | `2 weekend sessions` (45 mins each) | Present a structured 2-minute root-cause diagnosis covering data checks first. |
| **4. Follow-Up Peer Mock Session** | Schedule one additional 20-minute mock interview with a PLP peer/mentor focusing specifically on live follow-up probing. | `By next week` | Receive feedback confirming sharper pacing and clearer executive takeaways. |
