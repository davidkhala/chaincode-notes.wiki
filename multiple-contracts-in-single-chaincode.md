# Why
For code split
- ledger data is integral for multiple contract. Data are shared among contract.
- The only affected part due to contract source code division is `fcn` (function name).

# How
- function name adjustment due to contract namespace: `<contract name>:<function name>`

## nodejs
common libs
- [source code](https://github.com/davidkhala/fabric-common-chaincode-node/tree/master/contract-api)
- [wiki](https://github.com/davidkhala/fabric-common-chaincode-node/wiki)
## Go
common libs
- [source code](https://github.com/davidkhala/fabric-common-chaincode-golang/tree/master/contract-api)


