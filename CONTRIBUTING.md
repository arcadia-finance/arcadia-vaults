# Contributing to Arcadia Vaults

Thank you for your interest in contributing to Arcadia Vaults! This document provides guidelines and instructions for contributing to this innovative DeFi primitive for multi-asset collateral management.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Environment](#development-environment)
- [Contributing Guidelines](#contributing-guidelines)
- [Testing](#testing)
- [Security](#security)
- [Community](#community)

## Code of Conduct

This project adheres to a standard of professionalism and respect. We expect all contributors to:

- Be respectful and inclusive in all interactions
- Provide constructive feedback
- Focus on what's best for the protocol and its users
- Show empathy towards other community members

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- [Git](https://git-scm.com/)
- [Foundry](https://book.getfoundry.sh/getting-started/installation) (our development framework)
- [Node.js](https://nodejs.org/) (v16 or higher)
- [Yarn](https://yarnpkg.com/) or [npm](https://www.npmjs.com/)

### Repository Structure

```
arcadia-vaults/
├── src/           # Core smart contracts
├── script/        # Deployment and utility scripts
├── test/          # Test suite
├── lib/           # External dependencies
└── foundry.toml   # Foundry configuration
```

## Development Environment

### 1. Clone the Repository

```bash
git clone https://github.com/arcadia-finance/arcadia-vaults.git
cd arcadia-vaults
```

### 2. Install Dependencies

```bash
forge install
```

### 3. Build the Project

```bash
forge build
```

### 4. Run Tests

```bash
forge test
```

## Contributing Guidelines

### Reporting Issues

If you find a bug or have a suggestion:

1. **Check existing issues** to avoid duplicates
2. **Create a new issue** with:
   - Clear title and description
   - Steps to reproduce (for bugs)
   - Expected vs actual behavior
   - Environment details (Solidity version, Foundry version)
   - Code snippets or transaction hashes if applicable

### Submitting Changes

#### Branch Naming

- `feat/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test additions or improvements
- `chore/` - Maintenance tasks

Example: `feat/multi-asset-pricing`

#### Commit Messages

Follow conventional commits format:

```
type(scope): subject

body (optional)

footer (optional)
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, semicolons)
- `refactor`: Code refactoring
- `test`: Test changes
- `chore`: Build process or auxiliary tool changes

Example:
```
feat(vault): add support for ERC-4626 vault tokens

Implements pricing logic for yield-bearing vault tokens
following the ERC-4626 standard.

Closes #123
```

#### Pull Request Process

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following our coding standards
3. **Add tests** for any new functionality
4. **Update documentation** if needed
5. **Ensure all tests pass**: `forge test`
6. **Update gas snapshots** if needed: `forge snapshot`
7. **Submit a pull request** with:
   - Clear description of changes
   - Link to related issue(s)
   - Screenshots or examples if applicable
   - Gas impact analysis for contract changes

### Coding Standards

#### Solidity Style Guide

- Follow the [Solidity Style Guide](https://docs.soliditylang.org/en/latest/style-guide.html)
- Use `solhint` for linting
- Maximum line length: 120 characters
- Use explicit function visibility
- Add NatSpec comments for all public/external functions

```solidity
/**
 * @notice Deposits assets into the vault
 * @param asset The asset to deposit
 * @param amount The amount to deposit
 * @return success Whether the deposit was successful
 */
function deposit(address asset, uint256 amount) external returns (bool success) {
    // Implementation
}
```

#### Testing Standards

- Write tests using Foundry's test framework
- Aim for high test coverage (>90%)
- Use fuzzing for mathematical functions
- Test edge cases and failure modes
- Name tests descriptively: `test_DepositEmitsEvent`

```solidity
function test_DepositEmitsEvent() public {
    vm.expectEmit(true, true, false, true);
    emit Deposit(address(this), asset, amount);
    vault.deposit(asset, amount);
}
```

## Testing

### Running Tests

```bash
# Run all tests
forge test

# Run with verbosity
forge test -v

# Run specific test
forge test --match-test test_Deposit

# Run with gas report
forge test --gas-report

# Run fuzz tests
forge test --fuzz-runs 10000
```

### Gas Optimization

When modifying contracts:

1. Run `forge snapshot` before changes
2. Make your changes
3. Run `forge snapshot --diff` to compare
4. Document significant gas changes in your PR

## Security

### Reporting Security Issues

**DO NOT** create public issues for security vulnerabilities.

Instead:
- Email: security@arcadia.finance
- Include detailed description and reproduction steps
- Allow time for remediation before public disclosure

### Security Best Practices

- Follow [Consensys Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/)
- Run Slither analysis: `slither .`
- Run Mythril analysis for critical functions
- Never commit private keys or sensitive data

## Community

### Communication Channels

- **Discord**: [Arcadia Finance Discord](https://discord.gg/arcadia)
- **Twitter**: [@ArcadiaFinance](https://twitter.com/ArcadiaFinance)
- **Docs**: [Arcadia Documentation](https://arcadiafinance.notion.site)

### Getting Help

- Check the [documentation](https://arcadiafinance.notion.site) first
- Search existing issues and discussions
- Ask in Discord #dev channel
- Tag `@arcadia-team` for urgent issues

## Recognition

Contributors will be:
- Listed in our CONTRIBUTORS.md file
- Mentioned in release notes for significant contributions
- Eligible for Arcadia contributor NFTs (coming soon)

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (see LICENSE.md).

---

Thank you for helping build the future of DeFi collateral management! 🚀
