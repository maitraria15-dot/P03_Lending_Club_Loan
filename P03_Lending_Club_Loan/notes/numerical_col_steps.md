1. The EDA framework: Remember these 7 steps
Think of EDA as answering seven questions.
The 7-step EDA framework
1. Understand
   
   What does the dataset contain? How many rows, columns and data types?
2. Summarise
   
   What are the mean, median, minimum, maximum and missing percentages?
3. Visualise
   
   What does the distribution look like? Is it skewed? Are there unusual patterns?
4. Investigate
   
   Are unusual values genuine, invalid, special codes or data-entry errors?
5. Compare
   
   How does the feature behave across different business segments or loan outcomes?
6. Decide
   
   Should we retain, flag, exclude, transform or investigate the feature further?
7. Document
   
   Record observations, evidence, decisions and reasons in a report.

Memorise this sequence:

Understand → Summarise → Visualise → Investigate → Compare → Decide → Document.

You can apply it to almost any dataset, not just LendingClub.
2. How we analyse each numerical column
This is the part I particularly want you to understand.

We have been following almost the same pattern for dti, annual_inc and now revol_util.

Let's break that pattern down.
Step A. Understand the feature
Before writing code, ask:
- What does this variable represent?
- What is its business significance?
- What type of data is it?
For example:
Feature	Business meaning
annual_inc	Borrower's yearly income
dti	Debt-to-income ratio
revol_util	Percentage of revolving credit being used
revol_bal	Outstanding revolving credit balance

You should be able to explain the feature in business language before analysing it.
Step B. Generate descriptive statistics
This is where we use .describe().
df["annual_inc"].describe(    percentiles=[0.25, 0.50, 0.75, 0.90, 0.99])



You get:
Statistic	What it tells you
Count	Available records
Mean	Average
Std	Spread of values
Min	Lowest value
25%	Lower quartile
50%	Median
75%	Upper quartile
90%	90% of observations are below this
99%	99% of observations are below this
Max	Highest value

How to think about these numbers:

Suppose annual income has:
- Mean = $78,000
- Median = $65,000
- 99th percentile = $270,000
- Maximum = $110 million
You should immediately ask:
1. Why is the mean higher than the median?
2. Why is the maximum so far away from the 99th percentile?
3. Are these extreme values genuine?
That's analytical thinking. You don't need to memorise every number.
Step C. Visualise the distribution
This is where you were feeling confused, so let's slow down.

There are three common visualisations you should know.










1. Histogram

Answers: How are values distributed?
- Concentrated in one range?
- Spread across a wide range?
- Right-skewed or left-skewed?













2. Boxplot

Answers: Are there potential extreme observations?
- Median
- Quartiles
- Whiskers
- Potential outliers













3. Log-transformed histogram

Answers: Does the distribution become easier to inspect when large values are compressed?

Particularly useful for income and balance variables.



Let's understand your annual income example.

Your original histogram looked like one tall bar near zero.

Why?

Because most borrowers earn thousands or hundreds of thousands, while a few report millions. Those extreme values stretch the X-axis.

After applying log10, we could see the main income distribution much more clearly.

Interview explanation:

"I use histograms to understand the distribution and skewness of numerical variables, and boxplots to identify potential extreme observations. For highly skewed financial variables, I may also inspect log-transformed distributions."

That's enough to explain the purpose.
Step D. Investigate unusual values
Now comes the important part.

Suppose your descriptive statistics show:
Feature	Observation
Annual income	Maximum $110M
DTI	Maximum 999
Revolving utilisation	Maximum 892.3%

You don't immediately remove these observations.

You investigate them.

The questions are:
1. How many such records exist?
2. What are the actual records?
3. Are there other columns that help explain them?
4. Are these legitimate values, special codes or errors?
This is why we wrote code such as:
df[df["dti"] == 999]



This is called filtering records based on a condition.

And:
(df["annual_inc"] > 5_000_000).sum()



This counts the records satisfying the condition.

You only need to remember two basic Python patterns:
Requirement	Python pattern
Filter records	df[df["column"] > value]
Count records	(df["column"] > value).sum()
Find missing values	df["column"].isnull().sum()
Calculate percentage	df["column"].isnull().mean() * 100
Calculate percentile	df["column"].quantile(0.99)
Get summary	df["column"].describe()
Find highest records	df.nlargest(10, "column")

These seven patterns will take you a long way in EDA.
Step E. Compare with business outcomes
This is where we move beyond statistical analysis.

For a credit-risk project, we eventually want to know:
- Do borrowers with higher DTI have higher default rates?
- Does revolving utilisation increase with default risk?
- Do borrowers with more delinquencies have worse repayment outcomes?
- Does income have a relationship with default probability?
For example, we might compare DTI across Fully Paid and Charged Off loans.

This is more valuable than simply knowing that the average DTI is 18.82.

However, we must first establish a valid target and ensure we aren't mixing ongoing loans with completed outcomes. We'll do this in the appropriate project stage.
Step F. Make a decision
Every investigation should end with a documented decision.

Use these five categories:
Decision	Meaning
KEEP	Valid and potentially useful
FLAG	Unusual value requiring attention
DROP	Not suitable for the intended prediction point
TRANSFORM	Consider a transformation
IMPUTE	Missing-value treatment required

For example, our current findings:
Feature	Finding	Current decision
annual_inc	Right-skewed, extreme high values	KEEP + INVESTIGATE
dti	999 and -1 values	FLAG
revol_util	Values above 100%	INVESTIGATE

These are provisional EDA decisions, not final preprocessing instructions.
Step G. Document
This is why we are creating Excel reports.

We don't want to perform an investigation and forget what we found.

Each feature should have a small record containing:
- Feature name
- Business meaning
- Missing percentage
- Mean and median
- 99th percentile
- Minimum and maximum
- Distribution observation
- Unusual values
- Investigation result
- Final recommendation
That's the actual purpose of our reports.
3. The exact workflow we'll follow for LendingClub
Now let's simplify our project. I don't want you creating 15 different Excel files for every small investigation.

We'll use a structured approach.
2. EDA.ipynb – Numerical analysis
Core workflow
Phase 1: Overall numerical profiling
- Identify numerical columns.
- Generate descriptive statistics.
- Calculate missing percentages.
- Export one master numerical summary.

Phase 2: Feature-level analysis

For each selected feature:
1. Understand business meaning.
2. Generate statistics.
3. Plot distribution.
4. Identify unusual values.
5. Investigate only when necessary.
6. Document the decision.

Phase 3: Relationships
- Numerical feature correlations.
- Feature relationships with loan outcomes.
- Identify potential credit-risk drivers.

Phase 4: Final EDA documentation
- Numerical findings.
- Categorical findings.
- Data-quality findings.
- Business observations.
- Recommendations for preprocessing.

Notice something important: we will not deeply investigate every one of the 113 numerical columns.

We'll do a broad analysis first, then investigate the features that actually require attention.
4. EDA versus preprocessing – don't confuse these
This is another thing I want you to remember.
EDA	Preprocessing
Identify missing values	Impute missing values
Identify outliers	Decide and apply outlier treatment
Observe skewness	Apply transformations if justified
Identify categorical variables	Encode categorical variables
Understand correlations	Perform feature selection
Identify invalid values	Correct or replace invalid values

EDA = Understand and decide.

Preprocessing = Implement the cleaning and transformations.

We should not start modifying our original LendingClub dataset during EDA.
5. Your personal EDA cheat sheet
I've condensed everything into a reference you can keep open while working.
Numerical EDA – Quick Reference
MEMORISE THE LOGIC, NOT EVERY LINE OF CODE

1. Understand

What does the feature mean?

2. Summarise
df[col].describe()df[col].isnull().mean() * 100



3. Visualise
sns.histplot(df[col].dropna())sns.boxplot(x=df[col])



4. Investigate
df[col].quantile(0.99)df[df[col] > threshold]



5. Compare
df.groupby("loan_status")[col].mean()



Use the comparison only after selecting appropriate, outcome-mature loan records.

6. Decide

KEEP / FLAG / DROP / TRANSFORM / IMPUTE

7. Document

Save findings and reasoning in your report.
 Copy cheat sheet
6. Let's change how we work together
I want you to become independent at writing the code, not just understanding my explanations.

From now on, for every new feature, we'll use a slightly different learning method.
Our new working method
1. I explain the objective.
   
   For example: "We want to understand the distribution of annual income."
2. You tell me what you think we should do.
   
   For example: "I should calculate mean, median, percentiles and plot a histogram."
3. You attempt the code.
   
   Even if you don't remember the syntax, try writing it.
4. I review and explain corrections.
   
   I'll explain why the code works, not just give you the corrected code.
5. You explain the result in business language.
   
   This is how we'll develop stakeholder communication skills.

