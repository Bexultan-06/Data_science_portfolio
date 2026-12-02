# Who will say yes to a bank's term deposit offer?

Individual project.

## Question

A Portuguese bank phoned its clients to sell a term deposit, a savings product where the money stays in the bank for a fixed period at a fixed interest rate. Phone calls cost time, and only 11% of clients said yes. Can the bank use information it has before the call to predict who is likely to say yes, and call those clients first?

## Data

- Source: Bank Marketing dataset (version `bank-additional-full`), UCI Machine Learning Repository. Created by S. Moro, P. Rita and P. Cortez (2014). Link: https://archive.ics.uci.edu/dataset/222/bank+marketing
- One row: one phone call to one client.
- Size: 41,188 rows and 21 columns: 20 input variables and the answer `y` (1 = the client took the deposit, 0 = the client did not).
- Inputs: age, job, marital status, education, existing loans, how and when the bank contacted the client, the result of an earlier campaign, and national economic indicators from the time of the call.
- File: `banking.csv` is in this folder.

## Method

I used logistic regression. It gives the probability that a client says yes, and each coefficient shows how one factor changes the odds of yes, so the result is easy to explain.

Preparation:

- I removed call length (`duration`). It is known only after the call ends, so it cannot help decide whom to call.
- The column `pdays` uses the value 999 for "never contacted before". I replaced it with a yes/no column and a day count that is 0 for these clients.
- I dropped two economic indicators (`emp_var_rate`, `euribor3m`) because they are almost copies of `nr_employed` (correlation above 0.9).
- I dropped `loan` and `day_of_week` because the share of yes answers is almost the same in every group.
- I split the data 80/20 into training and test sets, with the same share of yes in both, and also ran 5-fold cross-validation.

I trained two versions. The standard one treats all mistakes equally. The balanced one (`class_weight='balanced'`) counts a missed yes-client as a bigger mistake, because yes-clients are rare.

## Main result

The model ranks clients clearly better than random guessing (ROC-AUC 0.79, where 0.5 is guessing and 1 is perfect), but it is not strong. The standard version finds only 23% of the clients who would say yes, while the balanced version finds 64% of them, and then only 1 in 3 of its calls ends in yes. The factors that matter most: a successful earlier campaign roughly doubles the odds of yes compared with clients whose earlier contact failed, a call to a landline lowers the odds to about 0.7 of a mobile call, and a higher number of employed people in the economy (`nr_employed`) lowers the odds.

![Share of yes-clients found and share of successful calls for both model versions](key_plot.png)

## What I learned

Accuracy was misleading here: always answering "no" is right 89% of the time, and my first model scored only about 1 point higher. Looking at how many yes-clients the model finds, and how many calls are wasted, showed the real picture. Which version is better depends on how much a call costs compared with how much a new deposit is worth.

## Files

- `Portugal_banking_.ipynb`: the full analysis. Open it and run all cells from top to bottom.
- `banking.csv`: the data.
- Needs Python with `pandas`, `numpy`, `matplotlib`, `seaborn` and `scikit-learn`.
