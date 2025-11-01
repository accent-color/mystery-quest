# 🔮 Mystery Quest

**Encrypted Coordinate Scavenger Hunt**

> Search for hidden rewards with cryptographic hot/cold hints

---

## 🎮 Game Concept

**Mystery Quest** is a blockchain game where treasure locations are encrypted. Players submit guesses, and the contract verifies proximity without revealing exact locations!

### How It Works

```
1. Game Master hides treasures
   ├─ Coordinates encrypted (euint64)
   ├─ Reward amounts encrypted
   └─ Clues published publicly

2. Players search & guess
   ├─ Submit encrypted guesses
   ├─ Contract calculates distance (FHE)
   └─ Hot/Cold feedback

3. Winner claims
   ├─ Close enough → Reward unlocked
   ├─ Others keep trying
   └─ Location revealed after claim
```

## ⚡ Features

```
🗺️ Encrypted Treasure Locations
🎯 Distance-based Verification
🔥 Hot/Cold Feedback System
💰 Encrypted Rewards
🏆 Leaderboard
🎨 Map Visualization
```

## 🔐 Privacy Model

```
Treasure Location: euint64 (lat/lon encrypted)
Reward Amount: euint32 (encrypted)
Player Guesses: euint64 (encrypted)
Distance Calculation: FHE operations
Winner: Public after claim
```

## 🚀 Quick Start

```bash
git clone [repo]
npm install
npm run dev
```

## 🎯 Gameplay

```
1. View map with encrypted treasure markers
2. Submit guess coordinates (encrypted)
3. Receive hot/cold feedback
4. Refine search
5. Find treasure & claim reward!
```

## 💻 Tech Stack

```yaml
Game: React + Three.js (map)
Contracts: Solidity + FHEVM
Network: Sepolia
```

## 🏆 Scoring

```
First to find: 100% reward
Close second: 50% reward
Participation: 10 points
```

## 📄 License

MIT - [LICENSE](LICENSE)

---

**🔮 Mystery Quest** • *Find the encrypted treasure*
