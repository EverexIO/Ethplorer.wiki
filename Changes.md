## Nov 3, 2026

* ``getTxInfo``: ``rawValue`` is the exact transaction value in wei as a decimal string, as documented and as in ``getAddressTransactions`` (it used to be the value in ETH)
* ``getAddressHistory``, ``getTokenHistory``: ``value`` is the exact operation value in the smallest unit of the token, as a string
* ``getAddressInfo``: the ``tokens`` list is limited to 100 balances for ``freekey``; the balances with the highest USD value are kept

## v1.8 Oct, 2026

* **https://api.worldplorer.com**: World Chain API is now available.
* **Blastplorer explorer** has become deprecated

## v1.64 May 28, 2025

* added the ``functionName`` for ``getTxInfo``
* Fixed an issue with ``getTxInfo`` where the following fields were not returned in the request: ``nonce``, ``gasPrice``, ``methodId``.

## Mar 28, 2025

* **https://hoodi-api.ethplorer.io**: Ethereum Testnet Hoodi is now available.

## v1.62 Feb 21, 2025

* added the ``rawValue`` for ``getTxInfo``
* added the ``rawValue``, ``usdPrice``, ``usdValue`` for ``getAddressTransactions``

## v1.60 Oct 3, 2024

* **https://api.lineaplorer.build**: Linea L2 Mainnet is now available.

## v1.44 Aug 5, 2024

* added the rawbalance field for getTopTokenHolders

## Mar 15, 2024

* The Goerli network has become deprecated. The [Goerli Explorer](https://goerli.ethplorer.io) is set to read-only mode.

## v1.40 Feb 28, 2024

* **https://sepolia-api.blastplorer.info**: Blast L2 Testnet Sepolia is now available.

## v1.30 Oct 3, 2023

* **https://goerli-api.ethplorer.io**: Ethereum Testnet Goerli is now available.

## v1.20 Jul 25, 2023

* **https://api.binplorer.com**: Binance Smart Chain API is now available.

## v1.10 Jun 22, 2023

* **[getAddressInfo](https://github.com/EverexIO/Ethplorer/wiki/Ethplorer-API#get-address-info)**: added parameter `showTxsCount: [=false|true]` # set to true to get `countTxs` in response. 
