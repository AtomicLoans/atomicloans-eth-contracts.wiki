## Changes to secrets

The [Paper](https://arxiv.org/pdf/1901.05117.pdf) refers to Secret A1, A1, B1, B2. The current version of Atomic Loans, has Secret A and B for the Loan, and a Secret A and B for each Auction (Sale). 

**Secret A** is revealed by the `Borrower` when withdrawing the loan, and is used to seize the collateral during [seizure period](https://github.com/bitcoin/bips/blob/master/bip-0197.mediawiki#seizure-period).

**Secret B** is revealed by the `Lender` when accepting the repayment of the loan by the `Borrower`.