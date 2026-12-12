# Interview Preparation: Junior Data Analyst

Enoch Baraka. Replace every with real details before using these answers, and only say what you actually did.

## Part A: Technical questions

### 1. Explain a LEFT JOIN

A LEFT JOIN returns every row from the left table and the matching rows from the right table. Where there is no match, the right-hand columns come back as NULL.

I use it when the left table is the population I care about and I must not lose rows. For example, to find users who never made a transaction:

```sql
SELECT u.user_id, u.signup_date
FROM users u
LEFT JOIN transactions t ON t.user_id = u.user_id
WHERE t.user_id IS NULL;
```

Two pitfalls I watch for:

- Filtering the right table in WHERE (for example WHERE t.status = 'completed') silently turns the join into an INNER JOIN. I put that condition in the ON clause instead.
- One-to-many matches multiply rows, so I check row counts before and after the join, and aggregate before joining when needed.

### 2. How do you handle missing data?

1. **Quantify:** how much is missing, in which columns, and is it concentrated in a segment?
2. **Ask why:** is it random, related to other variables, or related to the missing value itself? A blank plan type is different from a blank income, because high earners skip the question.
3. **Choose a treatment that fits:** drop rows when very few are affected and bias is unlikely; impute with the median (skewed numeric) or mode (categorical) and add a was\_missing flag where missingness may carry information; keep NULL as its own category when unknown is meaningful; go back to the data owner when a field should never be empty.
4. **Document it:** my cleaning function returns a cleaning log (rows affected, rule applied), so any reader can see what changed and why.
5. **Check sensitivity:** I compare results with and without the imputed rows. If the conclusion flips, I say so.

### 3. Mean versus median

The mean is the arithmetic average and is pulled by extreme values. The median is the middle value and is robust to outliers.

For skewed data such as transaction amounts, salaries or revenue per customer, a few large values drag the mean up, so the median describes the typical case better. Example: if nine customers spend KES 500 and one spends KES 50,000, the mean is KES 5,450 but the median is KES 500. I report both and look at the distribution before choosing which to headline. A big gap between them is itself a finding: it signals skew or outliers.

### 4. What does a p-value mean?

A p-value is the probability of seeing a result at least as extreme as the one observed, assuming the null hypothesis is true (for example, that the new onboarding screen has no effect on conversion).

A small p-value (commonly below 0.05) means the data would be unusual if there were no effect, so we have evidence against the null. It is not the probability that the null is true, and it says nothing about how large or important the effect is. So I always report it with the effect size and a confidence interval, and consider sample size and practical meaning. A tiny lift can be significant with a huge sample but not worth acting on.

### 5. How would you investigate a sudden drop in sales?

1. **Validate the data:** is it a pipeline, tracking or reporting issue? Compare with another source such as payments or finance. Check for missing days or duplicate loads.
2. **Size and time it:** how big is the drop versus normal seasonality (same weekday, last month, last year)? When exactly did it start?
3. **Segment it:** split by product, region, channel, customer type, price band and device. A drop in one segment points to a specific cause; an even drop points to something global.
4. **Break the funnel into parts:** revenue = visitors x conversion x average order value, so I find which term moved.
5. **List causes and test each:** internal (price change, release or bug, stock-outs, campaign ended, payment failures) and external (holiday, competitor, economic or policy change). Match each against the timeline.
6. **Quantify and recommend:** estimate how much each driver explains, propose a fix or further test, and set up a monitor so it is caught sooner next time.

## Part B: Behavioural questions (STAR)

Question: Tell me about a time you used data to solve a problem.

- Situation: Data tabulated from a conference on how it went and the reviews made by the attendees.

* Task: Assigned as a data analyst to record the reviews made by the attendees and analyze accordingly while giving a way forward.

- Action: As a data analyst I prepared a google form for the attendees and used it to get their reviews on the conference. Later on I analyzed the data and their complains and also what went well and gave feedback on the way forward plus suggestions for a better conference.

* Result: After consideration from the event organizers on the feedback and suggestions given to the they managed to adopt them and a consecutive event produced better results

Question: Tell me about a time you had to explain a technical result to a non-technical audience.

- Situation: I was assigned an audience to explain them a technical result of work that had been done and they were to use this for a certain event in three weeks time.

* Task: As the 'teacher' in this certain situation I was to explain the results to my audience.

- Action: Step by step I took my audience through everything and on our final session I arranged a Q&A to address their concerns&#32;

* Result: Based on the information gained from me the audience was able to attend their event and performed well others even getting awards for their exemplary performance. They ended up enjoying the event and look forward to similar in the near future.

## 
