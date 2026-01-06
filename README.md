🧱 Foundry UUPS Upgradeable Box Example

This repository demonstrates a minimal, production-style implementation of an upgradeable smart contract system using:

UUPS proxy pattern (ERC-1822 / ERC-1967)

OpenZeppelin Upgradeable contracts

Foundry for scripting and testing

It includes:

Two upgradeable implementations (BoxV1 and BoxV2)

A UUPS proxy deployment script

An upgrade script

Tests validating correct upgrade behavior

This project is intended as a learning and reference implementation for UUPS upgrade flows.

📦 Architecture
User → ERC1967Proxy → Implementation (BoxV1 or BoxV2)


The proxy holds all storage.

The implementation contains only logic.

Upgrades are authorized via _authorizeUpgrade.

📁 Project Structure
src/
 ├─ BoxV1.sol         # Initial implementation
 └─ BoxV2.sol         # Upgraded implementation

script/
 ├─ DeployBox.s.sol   # Deploys BoxV1 + ERC1967Proxy
 └─ UpgradeBox.s.sol  # Upgrades proxy to BoxV2

test/
 └─ DeployAndUpgradeTest.t.sol

🧠 Contracts
BoxV1

Stores a single uint256 number

Read-only (no setter)

Returns version() == 1

BoxV2

Adds setNumber(uint256)

Returns version() == 2

Preserves storage layout

🚀 Deployment

Deploy BoxV1 behind a UUPS proxy:

forge script script/DeployBox.s.sol --broadcast

🔁 Upgrade

Upgrade the proxy to BoxV2:

forge script script/UpgradeBox.s.sol --broadcast


The script:

Fetches the most recent proxy deployment

Deploys a new BoxV2 implementation

Calls upgradeToAndCall on the proxy

🧪 Tests

Run the test suite:

forge test


The tests verify:

Proxy initially behaves as BoxV1

setNumber is unavailable before upgrade

After upgrade:

Version changes to 2

State is preserved

New functionality works

🔒 Upgrade Safety Notes

Uses OpenZeppelin’s UUPSUpgradeable

Initializers are disabled in constructors

Storage layout is preserved between versions

_authorizeUpgrade is currently open (no access control)

⚠️ Important:
_authorizeUpgrade should be protected (e.g. onlyOwner) in real production systems.

⚙️ Tooling

Solidity: ^0.8.30

Foundry

OpenZeppelin Contracts Upgradeable

forge-std

foundry-devops

📚 References

OpenZeppelin UUPS: https://docs.openzeppelin.com/contracts/5.x/api/proxy#UUPSUpgradeable

ERC-1967: https://eips.ethereum.org/EIPS/eip-1967

ERC-1822 (UUPS): https://eips.ethereum.org/EIPS/eip-1822

📄 License

MIT

Optional Improvements

You can extend this by:

Adding access control to upgrades

Adding events for upgrades

Adding a V3 implementation to demonstrate storage gaps

Adding a Paymaster / AA wrapper later 😈