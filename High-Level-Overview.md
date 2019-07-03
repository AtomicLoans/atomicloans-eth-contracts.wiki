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

## Atomic Loans Process step by step (without automator)

1. **Lender** creates Loan **Fund** with parameters for min/max loan amount, min/max loan duration, the interest rates, liquidation ratio, etc. (`Funds.sol`)
```js
function open(uint256,uint256,uint256,uint256,uint256,uint256,uint256,uint256,address,ERC20,Currency,Vars)
```
2. **Lender** funds the Loan **Fund** with ERC20 stablecoin tokens. (`Funds.sol`)
```js
function push(bytes32,uint256)
```
3. **Lender** generates (minimum) 4 secret hashes (1 for the debt agreement, and 3 for potential auctions) (`Funds.sol`)
```js
function gen(bytes32[])
```
4. **Lender** sets Bitcoin Pubkey (`Funds.sol`)
```js
function set(bytes)
```
5. **Borrower** requests loan from Loan **Fund** (`Funds.sol`)
```js
function req(bytes32,uint256,uint256,uint256,bytes32[4],bytes)
```
6. **Borrower** locks collateral in p2sh (`BitcoinCollateralProvider.js`)
```js
function lock (refundableValue, seizableValue, borrowerPubKey, lenderPubKey, secretHashA1, secretHashA2, secretHashB1, secretHashB2, loanExpiration, biddingExpiration, seizureExpiration)
```
7. **Lender** marks collateral as locked (`Loans.sol`)
```js
function mark(bytes32)
```
8. **Borrower** takes the loan amount (`Loans.sol`)
```js
function take(bytes32,bytes32)
```

**At this point, either the Borrower repays the loan, defaults on the loan, or the loan collateralization ratio falls below the liquidation ratio.**

### Repay Loan

1. **Borrower** repays loan (`Loans.sol`)
```js
function pay(bytes32,uint256)
```
2a. **Lender** accepts loan repayment (`Loans.sol`)
```js
function pull(bytes32,bytes32)
```
2b. **Lender** doesn't accept loan repayment and **Borrower** refunds repayment (`Loans.sol`)
```js
function unpay(bytes32)
```

### Default on loan or loan collateralization ratio below liquidation ratio

1. **Anyone** starts collateral auction process (`Loans.sol`)
```js
function sell(bytes32)
```
2. For the next hour, **Anyone** bids on the collateral (`Sales.sol`)
```js
function push(bytes32,uint256,bytes32,bytes20)
```
3. For the next hour, **Anyone** bids on the collateral (`Sales.sol`)
```js
function push(bytes32,uint256,bytes32,bytes20)
```
4. Both **Lender** and **Borrower** sign to move collateral to `Collateral Swap` script
```js
function sign(bytes32,bytes,bytes,bytes)
```
5. The **Lender** and **Borrower** provide Secrets A and B to allow collateral to be moved to `Collateral Swap` script
```js
function sec(bytes32,bytes32)
```
6. The **Bidder** redeems the `Collateral Swap` p2sh and reveals Secret C
```js
function refund (refundableTxHash, seizableTxHash, borrowerPubKey, lenderPubKey, agentPubKey, bidderPubKey, secretHashA1, secretD1, loanExpiration, biddingExpiration, seizureExpiration) {
```
7. **Anyone** enters Secret C into sales contract
```js
function sec(bytes32,bytes32)
```
8. **Anyone** finishes the auction and withdraws bid by taking their allotted funds
```js
function take(bytes32)
```

## Atomic Loans Process step by step (with automator)