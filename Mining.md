# Mining Guide

## Contents

- [**General information for mining**](#general-information)
- [**Ethereumfx changes**](#ethereumfx-changes)

## General Information

Ethereumfx is a Getfx fork. So most of ethereum documentation is applicable to etfx mining. You can check [introduction to mining](https://github.com/ethereum/wiki/wiki/Mining#introduction) and [mining](https://github.com/ethereum/wiki/wiki/Mining#introduction) ethereum wiki pages to find out how mining works. The process itself for Ethereumfx is the same.

## Ethereumfx changes

Even so mining itself is the same as in ethereum networks there are few changes implemented for Ethereumfx

### 51% attack guard

To protect network from 51% attack some changes were implemented in [core blockchain code](https://github.com/etfx-dev/go-etfx/blob/master/core/blockchain.go). Related changes can be found in commit [91509ff293c442923c8880ab6dbf8e860ae8fe84](https://github.com/etfx-dev/go-etfx/commit/91509ff293c442923c8880ab6dbf8e860ae8fe84)


### Reward Mechanism

Rewards in Ethereumfx start at 20 etfx and are decreasing by one every 5 000 000 blocks till it gets to 10 etfx. It will not change anymore after this. Code for reward calculation can be found [here](https://github.com/etfx-dev/go-etfx/blob/master/consensus/ethash/consensus.go) in accumulateRewards method.

### Difficulty adjustment

Difficulty adjustment mechanism was configured so that each block should seek to be found in 10 seconds.

