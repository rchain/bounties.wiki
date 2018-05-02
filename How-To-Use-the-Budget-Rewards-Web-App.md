**A [video tutorial](https://drive.google.com/file/d/12aOF6uV3lEnYBFtqV9KHllw-Xi-BB1Ux/view?usp=sharing) to compliment this page is available.** _You can ask for help in the [#bounties channel](https://discordapp.com/channels/375365542359465989/418562733727023114) and report usability issues in [#491](https://github.com/rchain/bounties/issues/491) too._

## Browsing and getting to know the system

**Be Advised: All pages are public.** We're accountable to each other and to all other interested parties.

As explained in a [short video][v] and detailed in [CONTRIBUTING][],
budgets are allocated to work items by at least three Members;
the average of at least three votes defines the budget.
Each Member decides how the budget is distributed over the collaborators as a reward for their participation.
The average of at least three reward votes sets the personal reward for each collaborator.

[v]: https://www.youtube.com/watch?v=vcIZSZmpO9E&feature=youtu.be
[CONTRIBUTING]: https://github.com/rchain/bounties/blob/master/CONTRIBUTING.md

To browse around:

- Go to the [budget/rewards web app](https://rewards.rchain.coop/) at https://rewards.rchain.coop/

  ![screenshot 2018-03-16 at 4 53 37 pm](https://user-images.githubusercontent.com/12161484/37547715-5ea43276-2941-11e8-8698-e8bddf9c458a.png)

- To review budgets, go to the "Budget" tab. In the "Budget Provisional" column is the average of the current votes for that issue's budget. The "Voter qty" column shows how many members have voted. Once three or more members vote on a budget, the average will appear under "Budget usd" and become the effective budget.

![screenshot 2018-03-16 at 5 18 09 pm](https://user-images.githubusercontent.com/12161484/37548345-29e53b12-2945-11e8-952c-b904448eab2e.png)


### Search by issue number

_The normal search box doesn't currently work for finding issues by number._ Click on the Num header; a search box opens up; enter the number:

![search by issue number](https://www.diigo.com/file/image/brpqocpzeeoqbpasszddqdqbsr/Issue+-+RChain+Bounty+Budget+and+Rewards+%28BETA%29.jpg)


## Login using github credentials

Log in to https://rewards.rchain.coop/ from the top-right tab. If logging in for the first time, hit the green button in the new window.

### Connect your Coop Membership

When counting votes, the app only includes those with linked membership.
Use the "Verify Coop Memebership" item in the login menu:

![verify](https://www.diigo.com/file/image/brpqocpzeeoqbrqpazddqdqddp/Status+-+RChain+Bounty+Budget+and+Rewards+%28BETA%29.jpg)

Membership costs $20. See _Becoming a Member_ in the [[RChain]] FAQ for details.

## Voting on Issue Budgets

- To vote, go to the "Issue" tab.
- Click the title of the issue for which you want to vote on the budget.
  - _Finding issues by numbers is a little tricky; see above._
- Go to "BudgetVotes"
- Click "New BudgetVote"
- In the "Amount" box, type your suggested budget. This amount can be changed until the end of the pay period (each month).

  ![screenshot 2018-03-16 at 5 19 05 pm](https://user-images.githubusercontent.com/12161484/37547732-7233c018-2941-11e8-9d36-f74fb9281b29.png)

## Voting on Rewards for Contributors

- Go to the [web app](https://rewards.rchain.coop/) and log in.
- Under the "More" drop-down menu, go to the "Reward Votes" tab.
- Unlike the "Budget" menu, this menu shows each *contributor* for each issue shown in the budget menu. Each member's reward is voted on as a percentage of the issue's budget. It is strongly recommended that you vote for every member of each issue, not just one individual, in order to ensure every member gets at least three reward votes; similarly to budget votes, if a contributor receives less than three votes, they will not be rewarded.

![screenshot 2018-03-16 at 6 18 10 pm](https://user-images.githubusercontent.com/12161484/37548508-6823fcc8-2946-11e8-9638-f7fdf6febf3e.png)

- Click the title of the issue you wish to vote for.
- In the box on the left labeled "Issue", go to the link for the same issue inside the box.

![screenshot 2018-03-16 at 6 25 11 pm](https://user-images.githubusercontent.com/12161484/37548658-6993bd90-2947-11e8-9567-d35bd16e3fed.png)

- Go to the "RewardVotes" tab.
- Here are all of the votes for rewards on this issue. Click on "New RewardVote"
- Find the contributor you wish to vote for in the drop-down menu and enter the percent of the budget you are allocating to them.

![screenshot 2018-03-16 at 6 26 43 pm](https://user-images.githubusercontent.com/12161484/37548692-b1852c6a-2947-11e8-8008-125d08b01a38.png)

## Create an Invoice

The final goal is get the whole system programmed into Rholang and to run the whole process on RChain.

The RChain payment process is in fact the reverse of a normal payment process. You create an issue, set a budget and the reward is defined by yourself and your peers. So you deliver the service and your reward is fixed. The rewards are publicly available to anyone under your github name. The bounty app takes care of setting budgets and rewards. A set of G-spreadsheets take care of the invoicing.

_**To be continued**_

Check your work and payment: all issues should appear with the reward in $
Click on the TAB Temp

Select "Duplicate"
Copy cell c1
Rename the tab "Copy of Temp" with a paste. (201803-github name should appear)
Download this tab as PDF and send it to ops@rchain.coop for verification.
After OK you send this PDF to invoices@coop.rchain
You will get paid as soon as possible.


The process evolves with experience; stay tuned to
[bounty-contract](https://github.com/rchain/bounties/labels/bounty-contract)
issues.
<!-- 2. [ ] This is the #bounties channel in Discord:
![image](https://user-images.githubusercontent.com/1913335/32598502-3f0ddc98-c53a-11e7-85e9-f95fc799dede.png) -->
