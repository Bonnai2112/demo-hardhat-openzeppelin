# Démo Hardhat 3 + OpenZeppelin v5

- `contracts/demo/EduToken.sol` : ERC-20 + `AccessControl` (`mint` réservé à `MINTER_ROLE`).
- `contracts/demo/EduBadge.sol` : ERC-721 + `Ownable(initialOwner)`, `tokenURI` en `ipfs://`.
- `test/OpenZeppelinDemo.ts` : tests `node:test` + viem, erreurs personnalisées décodées.

Prérequis : Node.js ≥ 22.13.

```bash
npm install
npx hardhat build
npx hardhat test nodejs test/OpenZeppelinDemo.ts
```
