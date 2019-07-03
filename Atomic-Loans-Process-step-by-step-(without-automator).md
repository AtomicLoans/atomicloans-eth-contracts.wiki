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