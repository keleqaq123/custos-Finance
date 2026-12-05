# Uniswap Developer Feedback — Custos Finance

Project: Custos Finance — ETHGlobal Agentic Markets, Continuity Track.

## What we built
Custos Finance is a Reality Launchpad on Giwa Sepolia — anyone can create a token around something real, with Proof of Reality and Blue V human-reviewed verified launches.

Token swaps route through the official Uniswap V2 Router deployed on GIWA Sepolia (0x4F1F5E8DE722e2773e7794af41ca0863457943C5). Our internal @custos/swap-sdk (packages/swap-sdk) calls the Router to execute swaps with explicit token approval, deadline and slippage protection. Reality launch tokens also trade through the same Router.

Relevant code:
- packages/swap-sdk/src/router.ts (lines 56–100) — Router class and swap method dispatch (swapExactETHForTokens, swapExactTokensForETH, swapExactTokensForTokens)
- apps/web/src/constants/index.ts (line 12) — Router address for GIWA Sepolia

## What worked well
- The Uniswap V2 Router interface is standard and well documented, which made integration straightforward.
- The V2 Router's swapExact* methods cover our needs (ETH to token, token to ETH, token to token) without custom logic.

## What could be better
- More deployment examples and Router addresses for smaller L2 testnets would help new teams get started faster.
- A canonical registry of official Router deployments per chain would make it easier to verify we are pointing at the right contract.

## Ease of use
8 / 10
