# Funds

The funds contract manages Loan **Funds** created by **Lenders**. It enables Lenders to pool their liquidity, and allows borrowers to request loans from this liquidity. Lenders can set their loan preferences, such as min/max loan amount, min/max loan duration, liquidation ratio, etc. 

The common functions in this contract are:

### open

The `lender` creates a new loan fund

```js
function open(
        uint256  mila_,  // Min Loan Amount
        uint256  mala_,  // Max Loan Amount
        uint256  mild_,  // Min Loan Duration
        uint256  mald_,  // Max Loan Duration
        uint256  rat_,   // Liquidation Ratio (to 6 decimal places)
        uint256  lint_,  // Hourly Interest Rate to ten decimal places (i.e. 0.000799086758% would be inputed as 7990868)
        uint256  lpen_,  // Liquidation Penalty Rate
        uint256  lfee_,  // Optional Automation Fee Rate
        address  agent_, // Optional Address Automated Agent
        ERC20    tok_,   // Debt Token
        Currency cur_,   // Currency contract
        Vars     vars_   // Variable contract
    ) public returns (bytes32 fund)
```