# Date : 11/12/2026
# Reg.no. : 212224040247

# Exno.7
Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Aim

To build a customized, prompt-driven application powered by a Large Language Model (LLM) that delivers tailored support for study planning, concept comprehension, brainstorming, and real-world problem-solving.

---

# AI Tools Required

ChatGPT

---

# Project Used

## STUDYGENIE – AI-Powered Personal Study Assistant

STUDYGENIE is an interactive, prompt-engineered AI tool built to help learners streamline their academic workflows and optimize how they study.

By taking in details such as the subject, specific topic, study window, proficiency level, and academic objectives, the LLM constructs a customized timetable, clear concept breakdowns, practice exercises, and targeted revision strategies.

---

# Explanation

A prompt-driven application interacts with a Large Language Model by feeding it carefully structured instructions.

The STUDYGENIE assistant handles a variety of academic tasks, including:

* Building tailored study schedules
* Breaking down complex subjects into simple terms
* Creating targeted practice exercises
* Condensing lengthy study materials into summaries
* Recommending effective revision techniques
* Drafting self-assessment quizzes
* Brainstorming academic project concepts
* Pinpointing knowledge gaps
* Advising on personalized learning strategies
* Compiling concise revision notes

This lab illustrates how iteratively refining a prompt yields substantially more relevant, accurate, and customized outputs from an AI model.

---

# Problem Statement

Design and implement a prompt-based personal study assistant that captures a learner's specific academic needs and outputs a tailored study roadmap using a Large Language Model.

The system must interpret the user's constraints and produce practical, relevant study material aligned with their available timeframe, subject matter, skill level, and target outcome.

---

# Prompt-Based Application

The solution is architected as an **AI Personal Study Assistant**.

### Input

The student supplies:

* Subject
* Topic
* Available study time
* Current knowledge level
* Learning goal
* Preferred learning method

### Processing

```text
User Requirements
       ↓
Prompt Construction
       ↓
Large Language Model
       ↓
Personalized Analysis
       ↓
Study Plan / Learning Content
       ↓
Student

```

### Output

The system delivers:

* A tailored study timetable
* Clear topic breakdowns
* Core theoretical concepts
* Practice problems
* A structured revision timeline
* Actionable study tips
* Self-test quiz questions

---

# Procedure

1. Define a specific academic need for a learner.
2. Specify the required user input parameters.
3. Draft an initial, basic prompt.
4. Run the prompt through an LLM.
5. Review the baseline output.
6. Enhance the prompt by incorporating learner-specific context.
7. Assign an explicit expert persona to the AI.
8. Introduce operational constraints and strict formatting rules.
9. Evaluate and contrast outputs across all prompt iterations.
10. Synthesize a final, optimized prompt template.
11. Assess the practical value of the final generated output.

---

# Selected Scenario

The Python program is:

```python
def study_plan(subject, topic):
    return f"Study {topic} in {subject}, practice problems, and revise."

subject = "Digital Electronics"
topic = "Karnaugh Maps"

print(study_plan(subject, topic))

```

Output:

```text
Study Karnaugh Maps in Digital Electronics, practice problems, and revise.

```

A student presents the following profile and requirements:

| Requirement | Details |
| --- | --- |
| Subject | Digital Electronics |
| Topic | Karnaugh Map |
| Available Time | 2 hours |
| Level | Intermediate |
| Goal | Exam preparation |
| Requirement | Explanation + practice questions |

---

# Prompt 1 – Simple Prompt

## Prompt

```text
Create a study plan for learning Karnaugh Maps in 2 hours.

```

## Output

```text
2-Hour K-Map Study Plan

1. Learn the basics – 30 minutes
2. Study K-Map rules – 30 minutes
3. Solve examples – 30 minutes
4. Practice problems – 20 minutes
5. Quick revision – 10 minutes

```

### Observation

While this basic prompt yields a generic time breakdown, it completely overlooks the learner's existing background and specific exam-prep goals.

---

# Prompt 2 – Context-Based Prompt

## Prompt

```text
I am an engineering student with intermediate knowledge of Digital Electronics.
I have 2 hours to prepare Karnaugh Maps for an upcoming exam.

Create a study plan that includes:
- Basic concepts
- K-Map rules
- Solved examples
- Practice problems
- Final revision

```

## Output

### First 30 Minutes – Concepts

Study:

* Boolean expressions
* SOP and POS
* Minterms and maxterms
* Truth tables

### Next 30 Minutes – K-Map Rules

Learn:

* 2-variable K-Map
* 3-variable K-Map
* 4-variable K-Map
* Grouping rules
* Don't-care conditions

### Next 40 Minutes – Practice

Solve:

* Simple Boolean expressions
* 3-variable problems
* 4-variable problems

### Final 20 Minutes – Revision

Review important rules and solve quick questions.

### Observation

Incorporating the student's academic background and exam objective shifts the output from generic advice to a much more targeted, relevant study plan.

---

# Prompt 3 – Role-Based Prompt

## Prompt

```text
Act as an experienced Digital Electronics professor and personal
study mentor.

I am an engineering student with intermediate knowledge.
I have exactly 2 hours to prepare Karnaugh Maps for an examination.

Create a focused study plan.

Include:
1. Concepts I should learn first
2. Important K-Map rules
3. Common mistakes
4. Solved examples
5. Practice questions
6. Final revision

Prioritize topics that are important for examinations.

```

## Output

### Step 1 – Fundamentals

Review Boolean algebra, SOP, POS, minterms and maxterms.

### Step 2 – K-Map Rules

Focus on:

* Adjacent cells
* Power-of-two grouping
* Largest possible groups
* Overlapping groups
* Don't-care terms

### Step 3 – Solved Examples

Practice 2-variable, 3-variable and 4-variable K-Maps.

### Common Mistakes

* Making diagonal groups
* Creating groups with incorrect sizes
* Missing possible larger groups
* Incorrectly handling don't-care terms

### Practice

Solve at least five K-Map problems.

### Final Revision

Review grouping rules and important shortcuts.

### Observation

Assigning a subject-matter expert persona prompts the AI to adopt an instructional tone, prioritizing exam-critical rules and highlighting typical student pitfalls.

---

# Prompt 4 – Advanced Structured Prompt

## Prompt

```text
You are an AI Personal Study Assistant for engineering students.

Create a personalized 2-hour study plan for Karnaugh Maps.

Student information:
- Academic level: Engineering student
- Knowledge level: Intermediate
- Subject: Digital Electronics
- Topic: Karnaugh Maps
- Available time: 2 hours
- Goal: Examination preparation

Follow these steps:

1. Identify the prerequisite concepts.
2. Divide the available time into learning sections.
3. Prioritize important examination topics.
4. Include short explanations.
5. Include common mistakes to avoid.
6. Provide practice questions.
7. Include a final revision session.
8. Use simple language.
9. Do not include topics outside Karnaugh Maps.
10. Make the plan realistic for exactly 2 hours.

Use this output format:

Study Goal
Prerequisites
Time Schedule
Important Concepts
Common Mistakes
Practice Questions
Final Revision

```

---

# Advanced Prompt Output

## Study Goal

Understand Karnaugh Maps and confidently solve Boolean simplification problems in an examination.

## Prerequisites

Before starting K-Maps, revise:

* Boolean algebra
* Logic gates
* SOP and POS
* Minterms and maxterms

## Time Schedule

| Time | Activity |
| --- | --- |
| 0–20 min | Review prerequisites |
| 20–45 min | Learn K-Map structure |
| 45–70 min | Study grouping rules |
| 70–100 min | Solve examples |
| 100–115 min | Practice questions |
| 115–120 min | Final revision |

## Important Concepts

* 2-variable K-Map
* 3-variable K-Map
* 4-variable K-Map
* Grouping
* Don't-care conditions
* SOP simplification
* POS simplification

## Common Mistakes

* Incorrect grouping
* Diagonal grouping
* Using invalid group sizes
* Missing larger groups
* Incorrect variable elimination

## Practice Questions

1. Simplify a 3-variable Boolean expression using K-Map.
2. Solve a 4-variable SOP problem.
3. Simplify an expression containing don't-care conditions.

## Final Revision

Spend the final five minutes reviewing grouping rules, common mistakes, and important formulas.

### Observation

The advanced structured prompt delivers the highest-value, best-organized output because it merges learner metadata, strict scope boundaries, step-by-step instructions, and a rigid output schema.

---

# Comparison of Prompt Outputs

| Feature | Simple | Context-Based | Role-Based | Advanced Structured |
| --- | --- | --- | --- | --- |
| Basic Study Plan | Yes | Yes | Yes | Yes |
| Personal Context | No | Yes | Yes | Yes |
| Expert Guidance | No | No | Yes | Yes |
| Time Optimization | Basic | Good | Very Good | Excellent |
| Common Mistakes | No | No | Yes | Yes |
| Practice Questions | No | Yes | Yes | Yes |
| Structured Output | Basic | Good | Very Good | Excellent |
| Personalization | Low | Medium | High | Very High |
| Overall Usefulness | Good | Very Good | Very Good | Excellent |

---

# Analysis

The experimental results confirm a direct link between prompt sophistication and the practical utility of the AI's output.

* The **simple prompt** yields only a barebones timeline without tailoring.
* The **context-based prompt** enhances relevance by factoring in the student's academic level, available hours, and exam goal.
* The **role-based prompt** elevates instructional depth by framing the model as a seasoned professor and study mentor.
* The **advanced structured prompt** achieves peak performance by uniting user context, explicit constraints, sequential rules, and a predictable formatting template.

Consequently, this advanced prompt architecture is ideal for powering the STUDYGENIE personal study assistant.

---

# Final Refined Prompt

```text
You are STUDYGENIE, an AI Personal Study Assistant designed for
engineering students.

Analyze the student's learning requirements and create a
personalized study plan.

Student Details:
- Subject: [Subject]
- Topic: [Topic]
- Academic Level: [Level]
- Current Knowledge: [Beginner/Intermediate/Advanced]
- Available Time: [Time]
- Learning Goal: [Goal]

Perform the following:

1. Identify required prerequisite concepts.
2. Prioritize the most important topics.
3. Divide the available time effectively.
4. Explain difficult concepts using simple language.
5. Identify common mistakes.
6. Provide suitable practice questions.
7. Include a revision session.
8. Adapt the plan to the student's knowledge level.
9. Do not include unnecessary topics.
10. Keep the plan realistic and achievable.

```

---

# Result

The prompt-driven **STUDYGENIE – AI Personal Study Assistant** was successfully engineered and validated using a Large Language Model. The lab confirmed that iterative prompt refinement yields progressively more tailored, structured, and actionable study outputs.

The finalized prompt template is ready to serve as the foundational instruction set for an academic assistant covering study scheduling, concept mastery, practice, and revision.

# Conclusion

This exercise illustrated how Large Language Models can be harnessed to build customized, prompt-based software tools. Output quality improved substantially as user context, expert personas, operational guardrails, and rigid formatting templates were layered into the instructions.

Ultimately, STUDYGENIE demonstrates how thoughtful prompt engineering transforms a general-purpose conversational AI into a specialized learning companion that drives productivity, creativity, and structured problem-solving.
