**Abstract:** Atomic swaps enable the transfer of value between the cryptocurrencies of various blockchains without the need to trust an intermediary. In this paper, we propose the concept of atomic loans, which utilize
atomic swap technology to allow market participants to create overcollateralized debt instruments in a trustless and disintermediated manner. The primary use cases for atomic loans include enabling fiat/stablecoin
access for cryptocurrency holders to participate within legacy systems, as well as enabling leverage for margin trading. We also introduce a bidding process for liquidating collateral in the case of default which provides the
ability for a more fair distribution of collateral.

#### References to existing docs: 

The current implementation of Atomic Loans has changed since [BIP 197](https://github.com/bitcoin/bips/blob/master/bip-0197.mediawiki) and [ERC 1850](https://github.com/ethereum/EIPs/issues/1850). It now includes liquidation in the case of the collateralization ratio going below the liquidation ratio. 

#### Changes to secrets

The [Paper](https://arxiv.org/pdf/1901.05117.pdf) refers to Secret A1, A1, B1, B2. The current version of Atomic Loans, has Secret A and B for the Loan, and a Secret A and B for each Auction (Sale). 

**Secret A** is revealed by the `Borrower` when withdrawing the loan, and is used to seize the collateral during [seizure period](https://github.com/bitcoin/bips/blob/master/bip-0197.mediawiki#seizure-period).

**Secret B** is revealed by the `Lender` when accepting the repayment of the loan by the `Borrower`. 

### Ethereum

On the **Ethereum** side, there are 3 major contracts. 

`Funds.sol`: 
Manages Loan Funds created by Lender, enabling them to create a pool of liquidity and allow borrowers to borrow from that liquidity. 

`Loans.sol`:
Manages Loans that have been requested from `Funds.sol` or created manually. 

`Sales.sol`:
Manages Collateral Auctions in the case that the loan goes below the minimum collateralization ratio or defaults. 

### Bitcoin

On the **Bitcoin** side, there are also 3 major contracts

`Collateral Script`:
Defines the script to be used for the refundable and seizable p2sh's for a debt agreement directly between a Lender and Borrower. 

`Collateral Agent Script`:
Defines an alternative script to the `Collateral Script` where the refundable and seizable p2sh's for a debt agreement is defined between a Lender, Borrower, and Automator agent. This script is similar to a 2 of 3 multisig where the Automator agent can reveal secrets in the case of repayment and act in the 2 of 3 multisig in order to ensure the collateral is moved to the necessary p2sh for auction. 

**Note:** The main difference between the Collateral Script and Collateral Agent Script, is the third party agent that provides a layer of trust to each side that certain parts of the debt agreement will be fulfilled. For example ensuring that lender accepts repayment of the loan, or signs the multisig to move the p2sh funds for auction. If the Lender and Borrower choose to create a debt agreement without the automator agent, they must be prepared for seizable/refundable periods. 

`Collateral Swap Script`:
Defines the p2sh script that the funds are sent to after the auction has finished where the pubkeyhash of the bidder is specified to avoid front running. 

## Atomic Loans Process step by step (with automator)