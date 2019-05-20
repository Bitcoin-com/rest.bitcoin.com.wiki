## Data Changes

The data format is slightly different fo address [utxo](https://rest.bitcoin.com/#/address/utxoSingle) and [unconfirmed](https://rest.bitcoin.com/#/address/unconfirmedSingle) endpoints. In v1 the returned data is formatted like so:

```
curl -X GET "https://rest.bitcoin.com/v1/address/utxo/bitcoincash:qzstp4swtxg40rkn0j769vta3vkwyw4jj5fmdl2vtm" -H "accept: application/json"

[
  {
    txid: "eed7a318c696ed608387390dbc05033ed29c9c4e5918abeddaa86553b28c7dba",
    vout: 1,
    scriptPubKey: "76a914a0b0d60e5991578ed37cbda2b17d8b2ce23ab29588ac",
    amount: 0.00001537,
    satoshis: 1537,
    height: 551105,
    confirmations: 31640,
    legacyAddress: "1FeexV6bAHb8ybZjqQMjJrcCrHGW9sb6uF",
    cashAddress: "bitcoincash:qzstp4swtxg40rkn0j769vta3vkwyw4jj5fmdl2vtm"
  }
]
```

In v2 the data is formatted like so:

```
curl -X GET "https://rest.bitcoin.com/v2/address/utxo/bitcoincash:qzs02v05l7qs5s24srqju498qu55dwuj0cx5ehjm2c" -H "accept: application/json"

{
  "utxos": [
    {
      "txid": "41e9a118765ecf7a1ba4487c0863e23dba343cc5880381a72f0365ac2546c5fa",
      "vout": 0,
      "amount": 0.01,
      "satoshis": 1000000,
      "height": 577125,
      "confirmations": 5620
    }
  ],
  "legacyAddress": "1Fg4r9iDrEkCcDmHTy2T79EusNfhyQpu7W",
  "cashAddress": "bitcoincash:qzs02v05l7qs5s24srqju498qu55dwuj0cx5ehjm2c",
  "slpAddress": "simpleledger:qzs02v05l7qs5s24srqju498qu55dwuj0c20jv8m5x",
  "scriptPubKey": "76a914a0f531f4ff810a415580c12e54a7072946bb927e88ac"
}
```

We moved the addresses and scriptPubKey from the indivdual UTXO to the parent object.

## Single and Bulk Endpoints

In REST v2 we have single and bulk endpoints for each requests type. For example if you want to get address details for a single address you would use the [address details single](https://rest.bitcoin.com/#/address/detailsSingle) endpoint. If however you need address details for up to 20 addresses per request you would use the [address details bulk](https://rest.bitcoin.com/#/address/detailsBulk) endpoint.

## Rate limits

Each endpoint has a rate-limit of 60 requests per minute. You can check the following HTTP Response headers to see how many requests you have remaining

```
 x-ratelimit-limit: 60
 x-ratelimit-remaining: 59
```

Bulk endpoints can accepts up to 20 items per request in the `POST` body. We're building a pro-tier service where each endpoint can have up to 600 requests per minute and each bulk endpoint can accepts up to 100 items per request. Please contact me if you're interested in being part of this paid pro-tier.

## Deprecated endpoints

Our developer platform is no longer supporting the Wormhole Protocol. As such the following endpoint are deprecated and completely removed in v2.

### dataRetrieval

- [/dataRetrieval/balance/{address}/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalBalance)
- [/dataRetrieval/balancesForAddress/{address}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalBalancesForAddress)
- [/dataRetrieval/balancesForId/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalBalancesForId)
- [/dataRetrieval/balancesHash/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalBalancesHash)
- [/dataRetrieval/crowdSale/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalCrowdSale)
- [/dataRetrieval/currentConsensusHash](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalCurrentConsensusHash)
- [/dataRetrieval/grants/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalGrants)
- [/dataRetrieval/info](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalInfo)
- [/dataRetrieval/payload/{txid}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalPayload)
- [/dataRetrieval/property/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalProperty)
- [/dataRetrieval/seedBlocks/{startBlock}/{endBlock}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalSeedBlocks)
- [/dataRetrieval/STO/{txid}/{recipientFilter}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalSto)
- [/dataRetrieval/transaction/{txid}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalTransaction)
- [/dataRetrieval/blockTransactions/{index}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalBlockTransactions)
- [/dataRetrieval/blockTransactions/{index}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalPendingTransactions)
- [/dataRetrieval/properties](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalProperties)
- [/dataRetrieval/frozenBalance/{address}/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalFrozenBalance)
- [/dataRetrieval/frozenBalanceForAddress/{address}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalFrozenBalanceForAddress)
- [/dataRetrieval/frozenBalanceForId/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalFrozenBalanceForId)
- [/dataRetrieval/ERC721AddressTokens/{address}/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalERC721AddressTokens)
- [/dataRetrieval/ERC721PropertyDestroyTokens/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalERC721PropertyDestroyTokens)
- [/dataRetrieval/ERC721PropertyNews/{propertyId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalERC721PropertyNews)
- [/dataRetrieval/ERC721TokenNews/{propertyId}/{tokenId}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalERC721TokenNews)
- [/dataRetrieval/ownerOfERC721Token/{propertyId}/{tokenId}/{address}](https://rest.bitcoin.com/v1#/dataRetrieval/dataRetrievalOwnerOfERC721Token)

### payloadCreation

- [/payloadCreation/burnBCH](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationBurnBCH)
- [/payloadCreation/changeIssuer/{propertyId}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationChangeIssuer)
- [/payloadCreation/closeCrowdSale/{propertyId}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationCloseCrowdSale)
- [/payloadCreation/grant/{propertyId}/{amount}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationGrant)
- [/payloadCreation/crowdsale/{ecosystem}/{propertyPrecision}/{previousId}/{category}/{subcategory}/{name}/{url}/{data}/{propertyIdDesired}/{tokensPerUnit}/{deadline}/{earlyBonus}/{undefine}/{totalNumber}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationCrowdsale)
- [/payloadCreation/fixed/{ecosystem}/{propertyPrecision}/{previousId}/{category}/{subcategory}/{name}/{url}/{data}/{amount}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationFixed)
- [/payloadCreation/managed/{ecosystem}/{propertyPrecision}/{previousId}/{category}/{subcategory}/{name}/{url}/{data}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationManaged)
- [/payloadCreation/participateCrowdSale/{amount}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationParticipateCrowdSale)
- [/payloadCreation/revoke/{propertyId}/{amount}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationRevoke)
- [/payloadCreation/sendAll/{ecosystem}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationSendAll)
- [/payloadCreation/simpleSend/{propertyId}/{amount}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationSimpleSend)
- [/payloadCreation/STO/{propertyId}/{amount}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationSTO)
- [/payloadCreation/freeze/{toAddress}/{propertyId}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationFreeze)
- [/payloadCreation/unfreeze/{toAddress}/{propertyId}](https://rest.bitcoin.com/v1#/payloadCreation/payloadCreationUnfreeze)
- [/payloadCreation/issueERC721Property/{name}/{symbol}/{data}/{url}/{totalNumber}](https://rest.bitcoin.com/v1#/payloadCreation/payloadIssueERC721Property)
- [/payloadCreation/issueERC721Token/{propertyId}/{tokenId}/{attributes}/{url}](https://rest.bitcoin.com/v1#/payloadCreation/payloadIssueERC721Token)
- [/payloadCreation/transferERC721Token/{owner}/{receiver}/{propertyId}/{tokenId}](https://rest.bitcoin.com/v1#/payloadCreation/payloadTransferERC721Token)
- [/payloadCreation/destroyERC721Token/{propertyId}/{tokenId}](https://rest.bitcoin.com/v1#/payloadCreation/payloadDestroyERC721Token)
