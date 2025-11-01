# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#1`

Describe the purpose of your survey:
```
To identify reasons why entry and lower level employees are leaving the company and to prioritize changes management can make to improve retention and job satisfaction. The survey aims to measure satisfaction with pay, workload, career growth, management, workplace culture, training, and external/ personal reasons for leaving so that targeted interventions can be designed.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
-Target population: All current and recent (left within last 12 months) entry and lower level employees at the company (non-managerial roles).
-Sampling frame: HR personnel records / payroll list containing all employees and recent separations in those job levels (email addresses, job level, department, hire/leave dates). Includes current employees and those with a termination date within the last 12 months.
-Sampling units: Individual employees.
-Observational units: Individual responses.
```

Your 5-10 question survey:
```
Instructions: "Answer based on your most recent experience at [Company]. If you left within the last 12 months, answer thinking about the job you most recently held at the company. If you still work here, answer thinking about your current role."

1. Employment status (single choice)
- I currently work at [Company] in an entry / lower-level (non-manager) role.
- I left [Company] within the last 12 months (entry / lower-level role).

2. Primary reason for leaving or thinking about leaving (single choice)
- Compensation (salary/benefits)
- Lack of career advancement / promotion opportunities
- Workload / excessive hours / burnout
- Poor supervision or management style
- Company culture / team fit
- Better opportunity elsewhere (e.g., different company/industry)
- Personal reasons (family, relocation, schooling, health)
- Other (please specify)

3. Rate your satisfaction (1–5) with the following while in your role (matrix)
- Pay/benefits
- Opportunities for promotion/career development
- Quality of supervision/management
- Workload and work–life balance
- Training and onboarding
- Recognition for good work
(Scale: 1 = Very dissatisfied, 2 = Dissatisfied, 3 = Neutral, 4 = Satisfied, 5 = Very satisfied)

4. Did you receive a formal performance review in the last 12 months? (single choice)
- Yes
- No

5. If you answered “Dissatisfied” or “Very dissatisfied” to any items in Q3, which one issue mattered most? (single choice / conditional)
- Compensation
- Promotion / career path
- Management / supervision
- Workload / hours
- Training / skills development
- Team / culture
- Other (specify) 

6. Which of the following changes would have most likely influenced you to stay or be more satisfied? (select up to 2)
- Higher base pay or better benefits
- Clear promotion path and development plan
- Better manager training / change in supervision
- More flexible hours / remote work options
- Reduced workload or more staffing support
- Improved onboarding and training
- Better recognition / rewards
- No change would have influenced me
- Other (specify)

7. Estimate how long you planned to stay when you accepted your role (single choice)
- < 6 months
- 6–12 months
- 1–2 years
- 2–5 years
- Long-term

8. Would you recommend [Company] as an employer to a friend looking for a similar job? (single choice)
- Definitely yes
- Probably yes
- Not sure
- Probably not
- Definitely not
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
Sample type: Stratified probability sample with stratification at the province / census metropolitan area (CMA) level (27 strata total), and a designed rejective sampling approach to oversample volunteers.

Sample size: A field sample of approximately 50,000 units was used. About 40,000 invitation letters to the electronic questionnaire were sent and a completion of ~24,000 questionnaires was expected (the documentation reports these operational sample figures). The final overall response rate was 41.9%. 

Target population: All persons 15 years of age and older living in the 10 provinces of Canada (excludes full-time residents of institutions and excludes the territories). Respondents must be non-institutionalized persons aged 15+. 

Sampling frame: The frame combined landline and cellular telephone numbers obtained from the Census and administrative/billing sources linked to Statistics Canada’s dwelling frame. Records on the frame are groups of telephone numbers associated with addresses; this improved household coverage compared to older random-digit-dialing frames. 

Survey mode: Mixed mode: Electronic self-completed questionnaire (online) and CATI (computer-assisted telephone interviewing). Respondents were offered English or French; no proxy responses allowed. 

Timeline: September 4, 2018 – December 28, 2018. 

Response rate: Overall response rate = 41.9% (as reported in the methodology). 

Weights: A person-level weight WGHT_PER is provided on the microdata for estimating numbers of persons in the target population. Weights were adjusted to account for the rejective sampling approach (re-weighting non-volunteer respondents who were not sub-sampled) and to align weighted income distributions with the 2017 Canadian Income Survey by province. Bootstrap weights were also provided for design-based variance estimation. 

Data processing: Extensive automated and manual edits (flow edits, range checks) were applied via the CATI system and head-office processing. Family and relationship consistency checks were run. Processing used SSPE generalized processing utilities with standard quality-control workflows. 

Cleaning, imputation, etc.: Item nonresponse was primarily handled with donor imputation (nearest-donor selected via a score function). When donor imputation was not possible, mean imputation among donor pools was used. Imputation occurred in multiple steps (income imputation, formal volunteering variables, informal volunteering, donation variables, etc.). Income question responses were partially replaced by linkage to tax records: personal income was obtained through linkage to 2017 T1FF for 81.9% of respondents; family income was obtained for 81.7%. Missing income for others was imputed. 

Sources of error:
- Sampling error: inherent to probability sampling; design-based variance estimation was provided via bootstrap weights.
- Coverage error: households without telephones or not on the linked frame may be excluded.
- Processing error: possible but minimized via automated edits, CATI flow checks, and head-office review.

Limitations / known biases: Low overall response rate (41.9%) raises risk of nonresponse bias despite weighting adjustments.
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 19/10/2025`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
