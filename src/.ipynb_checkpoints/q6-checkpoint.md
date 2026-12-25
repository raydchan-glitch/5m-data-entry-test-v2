# Question 6 — AI Literacy: Prompt Engineering

**Format:** Short Answer

---

Read both prompts below carefully, then answer the questions that follow.

**Prompt A**

> I am a marketing manager at a retail company and we have just finished a three-month campaign. My team has collected customer feedback through an online survey and we now have about 500 responses stored in a spreadsheet. Each response includes the customer's age group, the product they purchased, their satisfaction rating from 1 to 5, and a short written comment. I need to present the findings to our CEO next Friday in a way that is easy to understand. Can you analyse this data for me, highlight which age groups and products have the lowest satisfaction scores, identify the most common complaints from the written comments, and summarise everything in a short paragraph I can use as an executive summary?

**Prompt B**

> **Role:** You are a data analyst helping a retail marketing team.  
> **Task:** Analyse customer survey data from a 3-month campaign.  
> **Data:** 500 responses containing age group, product purchased, satisfaction rating (1-5), and written comments.  
> **Steps:**
> 1. Identify age groups and products with the lowest satisfaction scores.
> 2. Extract the most common themes from the written comments.
> 3. Summarise findings in an executive summary paragraph.
>
> **Audience:** CEO presentation on Friday.  
> **Constraints:** Keep the summary concise and free of technical jargon.

---

## Task 1 — Analysis

**(a)** Which prompt do you think will get a better response from an AI? State your choice (A or B).

**Answer:**  
B

---

**(b)** Give **two reasons** to support your choice.

**Reason 1:**  
Prompt B uses parameter to limit the scope of the LLM in order to ensure that the EDA output from LLM is in the shoes of a Data Analyst rather than from the analytical view of a marketing manager. 

**Reason 2:**  
By prompting the LLM to play the role as Data Analysis, the approach uses in the set of Data follows Machine Learning workflow structurely e.g. ETL & EDA

---

**(c)** What is **one strength** of the prompt you did NOT choose?

**Answer:**  
Identify the most complaints from the written comments

---

## Task 2 — Rewrite

Rewrite either prompt by borrowing **one element** from the other to make it stronger. Then explain what you borrowed and why.

**Your rewritten prompt:**

You are a Data Analyst consultant for a marketing campaign company.
Attached excelsheet contains 500 responses from online survey, containing columns for age, purchased product, satisfactory rating and comments.
The dataset has to be presented in a meaningful way for story telling to my CEO with the aid of visualization like box-plot or scatter plot.
Optional to group the data from the columns into various grouping like age 20 to 30 into Group 1 for the plotting purposes so that it is easier to understand.
Provide a 1 page executive summary with only essential key points in an event my audience has limited time to run through the details.

**What you borrowed and why:**  
I borrowed "Data Analyst"
There will be output differences between Prompt A and B because of the keyword "Data Analyst"
In Prompt A, LLM is taking up the role as a Marketing Manager working Data analysis.
While Prompt B, LLM is putting on the hat of a Data Analyst working Data analysis.

---