

```js
export const ARCHER_RELAY_URI: { [chainId in ChainId]?: string } = {
  [ChainId.MAINNET]: 'https://api.archerdao.io/v1/transaction',
}

export const ARCHER_GAS_URI: { [chainId in ChainId]?: string } = {
  [ChainId.MAINNET]: 'https://api.archerdao.io/v1/gas',
}


////// swap callback.ts \\\\\\

<<<<<<< canary -- Incoming Change
            .then(({ signedTx, fullTx }) => {
              const hash = keccak256(signedTx)
=======
            .then(async ({ signedTx, fullTx }) => {
              const hash = ethers.utils.keccak256(signedTx)



/////// src/pages/exchange/swap/[[...tokens]].tsx \\\\\\\\

              <<<<<<< canary -- Incoming Change
              =======
              import { ARCHER_RELAY_URI, INITIAL_ALLOWED_SLIPPAGE } from '../../../constants'
              import {
                ARCHER_ROUTER_ADDRESS,
                ChainId,
                Currency,
                CurrencyAmount,
                JSBI,
                Token,
                TradeType,
                Trade as V2Trade,
              } from '@sushiswap/sdk'
              =======
```