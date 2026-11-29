# UnitWise

Turns a syllabus unit into a ready-to-use teaching plan. Search for a topic, confirm the matched unit, and get hour-by-hour planning, teaching methods, lab work, student support and assessment.

## How it works

1. **Ingest**: 965 syllabus units (MSc Software Systems and MSc Theoretical Computer Science) are loaded from Excel and indexed in ChromaDB with cosine similarity.
2. **Retrieve**: a topic query returns the closest units. Branch and semester filters narrow the search, and weak matches are flagged by distance.
3. **Compute**: unit weightage and contact hours are calculated in Python, not by the LLM.
4. **Generate**: Gemini 2.5 Flash turns the matched unit and computed numbers into a structured JSON teaching plan.
5. **Serve**: a Gradio interface lets you search, pick a match and generate the plan.

### Weightage formula

    unit_score = topic_count * (1 + (theory_density + math_density) / 10)
    weightage % = 100 * unit_score / sum of unit_scores in the course
    contact hours = weightage % * (weekly L+T+P hours * 15 weeks)

Doing the math in Python keeps hours and percentages reproducible. The LLM only explains them.

