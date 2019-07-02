**Abstract:** Atomic swaps enable the transfer of value between the cryptocurrencies of various blockchains without the need to trust an intermediary. In this paper, we propose the concept of atomic loans, which utilize
atomic swap technology to allow market participants to create overcollateralized debt instruments in a trustless and disintermediated manner. The primary use cases for atomic loans include enabling fiat/stablecoin
access for cryptocurrency holders to participate within legacy systems, as well as enabling leverage for margin trading. We also introduce a bidding process for liquidating collateral in the case of default which provides the
ability for a more fair distribution of collateral.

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

1. **Lender** creates Loan **Fund** with parameters for min/max loan amount, min/max loan duration, the interest rates, liquidation ratio, etc. 
 * ```function open(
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
    ) public returns (bytes32 fund) {```
2. **Lender** funds the Loan **Fund** with ERC20 stablecoin tokens. 
3. **Lender** generates 4 secret hashes (1 for the debt agreement, and 3 for potential auctions)
4. **Lender** sets Bitcoin Pubkey
5. **Borrower** requests loan from Loan **Fund**
6. 

## Atomic Loans Process step by step (with automator)