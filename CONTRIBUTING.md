# Contributing to Arcadia Vaults

Thank you for your interest in contributing to Arcadia Vaults! This document provides comprehensive guidelines for contributing to this innovative DeFi primitive for multi-asset collateral management.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Project Architecture](#project-architecture)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Submitting Changes](#submitting-changes)
- [Security](#security)
- [Areas for Contribution](#areas-for-contribution)

## Code of Conduct

We are committed to providing a welcoming and inclusive experience for everyone. Please be respectful and constructive in all interactions.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally
3. **Set up the development environment** (see below)
4. **Create a feature branch** from `main`
5. **Make your changes** with clear, focused commits
6. **Test thoroughly** following our testing guidelines
7. **Submit a pull request** with a detailed description

## Development Setup

### Prerequisites

- **Foundry** (latest version)
  ```bash
  curl -L https://foundry.paradigm.xyz | bash
  foundryup
  ```

- **Git** with submodule support
  ```bash
  git submodule update --init --recursive
  ```

- **Node.js** (optional, for tooling)
  ```bash
  # Using nvm
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
  nvm install 20
  ```

### Environment Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/arcadia-finance/arcadia-vaults.git
   cd arcadia-vaults
   ```

2. Install dependencies:
   ```bash
   forge install
   ```

3. Build the project:
   ```bash
   forge build
   ```

4. Run tests:
   ```bash
   forge test
   ```

## Project Architecture

Arcadia Vaults is a sophisticated DeFi primitive built on the following core concepts:

### Core Components

```
src/
├── Factory.sol              # Creates and manages Vault NFTs
├── Vault.sol                # ERC-721 vault with multi-asset support
├── MainRegistry.sol         # Asset registration and pricing
├── OracleHub.sol            # Price oracle aggregation
├── Liquidator.sol           # Liquidation mechanism
├── RiskModule.sol           # Risk assessment utilities
├── Proxy.sol                # Upgradeable proxy pattern
├── actions/                 # Vault action implementations
│   ├── ActionBase.sol
│   ├── MultiCall.sol
│   └── ...
├── PricingModules/          # Asset pricing logic
│   ├── AbstractPricingModule.sol
│   ├── StandardERC20PricingModule.sol
│   ├── FloorERC721PricingModule.sol
│   └── ...
├── interfaces/              # Contract interfaces
├── security/                # Security-related contracts
│   ├── BaseGuardian.sol
│   └── ...
├── test/                    # Test utilities
└── utils/                   # Helper libraries
```

### Key Concepts

1. **Multi-Asset Vaults**: Each vault (ERC-721) can hold multiple asset types priced in a single base currency
2. **Pricing Modules**: Modular system for pricing different asset classes (ERC20, ERC721, ERC1155)
3. **Oracle Integration**: Aggregated price feeds with manipulation protection
4. **Liquidation**: Dutch auction-style liquidation with collateral factors
5. **Arcadia Lending**: First product built on Arcadia Vaults (separate repository)

### Architecture Flow

```
User → Factory.createVault() → Vault NFT (ERC-721)
     → Vault.deposit() → Assets locked in Vault
     → MainRegistry.getValue() → OracleHub.getRate() → Asset pricing
     → Liquidator.liquidate() → Dutch auction for undercollateralized vaults
```

## Coding Standards

### Solidity Style Guide

We follow the [Solidity Style Guide](https://docs.soliditylang.org/en/latest/style-guide.html) with the following conventions:

- **Line length**: 120 characters maximum
- **Indentation**: 4 spaces (no tabs)
- **Quotes**: Double quotes for strings
- **Number formatting**: Underscores for thousands (e.g., `1_000_000`)
- **Integer types**: Use `uint256` instead of `uint`

### Code Formatting

Always run the formatter before committing:

```bash
forge fmt
```

This ensures consistency with our `foundry.toml` configuration:
```toml
[fmt]
bracket_spacing = true
int_types = "long"
line_length = 120
number_underscore = "thousands"
quote_style = "double"
tab_width = 4
```

### NatSpec Documentation

All public and external functions must include comprehensive NatSpec:

```solidity
/// @notice Deposits assets into the vault
/// @param asset The asset contract address
/// @param assetId The ID of the asset (0 for ERC20)
/// @param amount The amount to deposit
/// @dev Emits Deposit event on success
/// @dev Reverts if asset is not allowed in the vault
function deposit(address asset, uint256 assetId, uint256 amount) external {
    // Implementation
}
```

### Naming Conventions

- **Contracts**: PascalCase (e.g., `MainRegistry`, `Vault`)
- **Functions**: camelCase (e.g., `deposit`, `getValue`)
- **Events**: PascalCase with past tense (e.g., `Deposited`, `Liquidated`)
- **Errors**: PascalCase with descriptive names (e.g., `InvalidAsset`, `InsufficientCollateral`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_LIQUIDATION_FEE`)
- **Private variables**: prefixed with underscore (e.g., `_owner`)

### Error Handling

Use custom errors instead of revert strings for gas efficiency:

```solidity
// Good
error InvalidAsset(address asset);
if (!isAllowed[asset]) revert InvalidAsset(asset);

// Avoid
require(isAllowed[asset], "Asset not allowed");
```

## Testing

### Test Structure

Tests are organized in `src/test/`:

```
src/test/
├── unit/                    # Unit tests for individual functions
├── integration/             # Integration tests for component interactions
├── fuzz/                    # Fuzz tests for property-based testing
├── invariant/               # Invariant tests for protocol properties
└── utils/                   # Test utilities and fixtures
```

### Running Tests

```bash
# Run all tests
forge test

# Run with verbose output
forge test -vvv

# Run specific test file
forge test --match-path "*/Vault.t.sol"

# Run specific test
forge test --match-test testDeposit

# Run with gas report
forge test --gas-report

# Run fuzz tests with high fuzz profile
FOUNDRY_PROFILE=hf forge test
```

### Test Profiles

We use different Foundry profiles for different testing scenarios:

- **default**: 50 fuzz runs (quick local testing)
- **dev**: 50 fuzz runs (development)
- **gh**: 200 fuzz runs (CI/CD)
- **hf**: 2,000 fuzz runs (high fuzz, pre-release)

### Writing Tests

#### Unit Tests

```solidity
function testDeposit_Success() public {
    // Arrange
    uint256 amount = 1000 * 10**18;
    
    // Act
    vm.prank(user);
    vault.deposit(address(asset), 0, amount);
    
    // Assert
    assertEq(vault.balanceOf(user), amount);
}
```

#### Fuzz Tests

```solidity
function testFuzz_Deposit(uint256 amount) public {
    // Bound inputs to valid ranges
    amount = bound(amount, 1, type(uint128).max);
    
    vm.prank(user);
    vault.deposit(address(asset), 0, amount);
    
    assertEq(vault.balanceOf(user), amount);
}
```

#### Invariant Tests

```solidity
function invariant_TotalSupplyEqualsDeposits() public {
    assertEq(vault.totalSupply(), handler.totalDeposited());
}
```

### Test Coverage Requirements

- **Core contracts** (Vault, Factory, MainRegistry): **95%+ coverage**
- **Pricing modules**: **90%+ coverage**
- **Action contracts**: **85%+ coverage**
- **Security contracts**: **95%+ coverage**

Generate coverage report:
```bash
forge coverage --report lcov
genhtml lcov.info -o coverage/
```

## Submitting Changes

### Pull Request Process

1. **Create a feature branch**:
   ```bash
   git checkout -b feat/your-feature-name
   ```

2. **Make focused commits** following [Conventional Commits](https://www.conventionalcommits.org/):
   ```
   feat: add support for Uniswap V3 LP positions
   
   - Implement UniswapV3PricingModule
   - Add tick range validation
   - Update tests for new asset type
   ```

3. **Ensure code quality**:
   ```bash
   forge fmt --check
   forge build
   forge test
   ```

4. **Update documentation** if needed:
   - README.md for user-facing changes
   - Architecture docs for structural changes
   - This CONTRIBUTING.md for process changes

5. **Fill out the PR template**:
   - Clear description of changes
   - Motivation and context
   - Testing performed
   - Breaking changes (if any)
   - Security considerations

### PR Review Criteria

- Code follows style guidelines
- Tests pass and coverage is maintained
- NatSpec documentation is complete
- No compiler warnings
- Security considerations addressed
- Gas optimizations considered

## Security

### Reporting Security Issues

**DO NOT** open public issues for security vulnerabilities.

Email security concerns to: `security@arcadia.finance`

Include:
- Detailed description of the vulnerability
- Steps to reproduce
- Potential impact assessment
- Suggested mitigation (if any)

### Security Considerations

When contributing, pay special attention to:

1. **Oracle Manipulation**: All price feeds must have manipulation protection
2. **Reentrancy**: Use checks-effects-interactions pattern and reentrancy guards
3. **Access Control**: Verify permissions on all sensitive functions
4. **Integer Overflow**: Use Solidity 0.8+ built-in overflow protection
5. **Liquidation**: Ensure fair liquidation incentives and timing
6. **Upgradeability**: Careful with proxy patterns and storage layouts

### Critical Code Paths

Extra review required for changes to:
- `Vault.sol` - Core vault logic
- `Liquidator.sol` - Liquidation mechanism
- `MainRegistry.sol` - Asset registration
- `OracleHub.sol` - Price aggregation
- `PricingModules/` - Asset valuation

## Areas for Contribution

### High Priority

1. **New Pricing Modules**
   - Uniswap V3 LP positions
   - Curve LP tokens
   - Pendle PT/YT tokens
   - EigenLayer restaking positions

2. **Oracle Improvements**
   - TWAP oracle integration
   - Multi-source aggregation
   - Manipulation detection

3. **Gas Optimizations**
   - Storage packing improvements
   - Batch operations
   - Calldata optimization

### Medium Priority

1. **Developer Experience**
   - SDK improvements
   - Better error messages
   - Deployment scripts

2. **Documentation**
   - Integration guides
   - Architecture deep-dives
   - Video tutorials

3. **Testing**
   - Additional fuzz tests
   - Invariant test expansion
   - Mainnet fork tests

### Low Priority

1. **Tooling**
   - Monitoring dashboards
   - Analytics scripts
   - CLI tools

2. **Integrations**
   - DeFiLlama adapter
   - Dune Analytics dashboards
   - Zapper/DeBank integration

### Good First Issues

Look for issues labeled `good-first-issue`:
- Documentation improvements
- Additional test cases
- Code comments
- Typo fixes

## Resources

- [Arcadia Finance Docs](https://arcadiafinance.notion.site)
- [Foundry Book](https://book.getfoundry.sh/)
- [Solidity Docs](https://docs.soliditylang.org/)
- [Arcadia Lending Repo](https://github.com/arcadia-finance/arcadia-lending)

## Questions?

- Open a [GitHub Discussion](https://github.com/arcadia-finance/arcadia-vaults/discussions)
- Join our [Discord](https://discord.gg/arcadia)
- Email: dev@arcadia.finance

## License

By contributing to Arcadia Vaults, you agree that your contributions will be licensed under the GNU Affero General Public License v3.0.

---

Thank you for helping build the future of DeFi collateral management! 🏛️