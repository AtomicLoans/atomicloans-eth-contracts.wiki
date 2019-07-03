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
        uint256  rat_,   // Liquidation Ratio
        uint256  lint_,  // Interest Rate
        uint256  lpen_,  // Liquidation Penalty Rate
        uint256  lfee_,  // Optional Automation Fee Rate
        address  agent_, // Optional Address Automated Agent
        ERC20    tok_,   // Debt Token
        Currency cur_,   // Currency contract
        Vars     vars_   // Variable contract
    ) public returns (bytes32 fund)
```

### push

The `lender` sends funds to loan fund

```js
function push(bytes32 fund, uint256 amt) public
```

### gen

The `lender` generates secret hashes for loan fund

```js
function gen(bytes32[] memory sechs_) public
```

### set pubkey

The `lender` sets the Bitcoin pubkey associated with their loan fund

```js
function set(bytes memory pubk) public
```