This is (_proposed in [PR 647](https://github.com/rchain/bounties/pull/647) to become_) a supplement to [CONTRIBUTING.md](https://github.com/rchain/bounties/blob/master/CONTRIBUTING.md) regarding the mechanics of invoicing.

See also:
<!--
  - [invoice preparation tutorial video](https://drive.google.com/file/d/1qq70BR-rlT0YCf4jjWnanAhmj8b4arhz/view)
-->
    - under review: [#661](https://github.com/rchain/bounties/issues/661)

[Operation Manager](mailto:ops@rchain.coop) (ops, @lapin7, HJ) administers the system.

- Each RAM has a personal folder in a Google Drive folder under **RChain/Contracts/Contractors**
  - _[Join rchain@googlegroups.com](https://groups.google.com/forum/#!pendingmember/rchain/join_) to get access._
- The folder is named like: `First and Last Name _ Github Name`. The folder contains 2 or 3 subfolders:
	- Invoices
	- Tax
	- Contract
- In the folder Invoices, you find a spreadsheet called _Your Github Name_. That spreadsheet is connected with [RChain's reward system](https://rewards.rchain.coop/) in order to collect the issues and rewards of a RAM.
- OPS prepares the initial set up of personal folders and documents
- Each RAM has a personal folder in RChain/Contracts/Contractors
- The folder is named like: First and Last Name _ Github Name. The folder contains 2 or 3 subfolders:
	- Invoices
	- Tax
	- Contract
- In the folder Invoices, you find a spreadsheet called "Your Github Name". That spreadsheet is connected with [RChain's reward system](https://rewards.rchain.coop/) in order to collect the issues and rewards of a RAM.
- OPS prepares the initial set up of personal folders and documents
- By changing the payment period from e.g. Mar/2018 to Apr/2018, RAM may create an invoice e.g. for March or for April:
	- <a href="https://youtu.be/jzly8XW1loQ"><img alt="explainer video: 3:10" src="https://img.shields.io/badge/explainer-3%3A10-red.svg" /></a>
	- duplicate TAB Temp to TAB "Copy of Temp" and rename the TAB to e.g. 201803
	- copy All of TAB 201803 and paste it as VALUES, in order to make it fixed.
- Submit the invoice
	- <a href="https://youtu.be/-yDROU93upU"><img alt="explainer video: 2:30" src="https://img.shields.io/badge/explainer-2%3A30-red.svg" /></a>
	- download 201803 as PDF and upload it to the personal folder "Invoices"
	- copy the link to the PDF and paste it in form [Declarations](https://docs.google.com/forms/d/e/1FAIpQLSe3ZxbwVL_yQZ7DTSw9V5VZod1U9XeZxDMZB7jupRCnx79erQ/viewform)
- Invoices can be made for each previous month and the form [Declarations](https://docs.google.com/forms/d/e/1FAIpQLSe3ZxbwVL_yQZ7DTSw9V5VZod1U9XeZxDMZB7jupRCnx79erQ/viewform) can be used anytime as long as the previous month is not just the month before the current month. So when it's for example April then you still can send an invoice for February. 
- As soon as the form Declarations is submitted, OPS will prepare a "payment register input" for the Finance team.
- After the Finance team has checked if the invoice is technically correct, a weekly Tuesday Payment Register will be made.
- The Tuesday Payment Register serves as source for OPS to suggest payments in the Gnosis Multi Sig wallet.
- A second signature is needed to execute the payment.
- The whole process takes weeks to complete.

## At the 9th of the month the payment process starts.
- There are 3 positions involved to approve payments: [CFO](invoices@rchain.coop), [COO](director2@rchain.coop), [OPS](ops@rchain.coop)
	- OPS checks the whole process
	- CFO makes every Tuesday a payment register
	- OPS proposes payments in the multisig Gnosis wallet based on the payment register
	- CFO or COO confirms the payment
	- RAM receives the RHOC
- The final payment decision is at the discretion of the Operations Manager and Coop Officers.

## Tax

- RChain Coop has to comply with the tax rules of the IRS. That means that at the end of the year RChain has to provide a list of payouts to contributors, with the amounts, through form 1099.
- If a contributor's rewards are more then $600 per year, then a [Fw9 tax form (For US citizens and residents)](https://www.irs.gov/pub/irs-pdf/fw9.pdf) has to be filled out [following the instructions here](https://www.irs.gov/instructions/iw9/index.html) and stored in the personal folder Tax.
- For US aliens living outside of the USA, the [W-8BEN tax form](https://www.irs.gov/pub/irs-pdf/fw8ben.pdf) has to be filled out [following the instructions here](https://www.irs.gov/instructions/iw8ben).

     NB: only lines 1, 2, 3, 4, and 7 are to be filled.

## Background

 - [#563](https://github.com/rchain/bounties/issues/563) Copy InvoiceTemplate to Personal Gsheet
 - [#548](https://github.com/rchain/bounties/issues/548) invoice support in rewards.rchain.coop
   - **wontfix** i.e. that's not how we're doing it
 - [#305](https://github.com/rchain/bounties/issues/305) Preparation of 201801 invoices
