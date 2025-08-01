Binplorer’s API can query information about BNB Chain tokens, balances, addresses, history of transactions, contracts, and custom structures. 

The same API is available for [Ethplorer](https://github.com/EverexIO/Ethplorer/wiki/ethplorer-api) (Ethereum mainnet explorer) and for the [other chains.](#supported-chains)

>There is no warranty for the provided data.
>By using the code, APIs, or widgets, you hereby agree with the [Terms of Usage and Privacy Policy](https://binplorer.com/privacy).
>
>The API service is free, but you must place references to the Binplorer API on your website. Alternatively, you can use Binplorer's direct links to transactions or addresses.



## API Key Limits

### Freekey limits

The free API key for development purposes is `freekey`. It is not recommended for production use.

Please do not overload the servers. See fair usage limits below:

    Requests are limited to 2 per second, 30/min, 200/hour, 1000/24hours, 3000/week.
    Max number of transactions/operations in response: 100
    Max allowed timestamp age: 30 days

### Personal key limits

_Only a single API key should be used per project. Creating several keys to exceed the limits violates our policy._

**To get a free personal API key**, please sign up for an **[Binplorer account](https://binplorer.com/wallet/#register)** and visit the [API Panel section](https://binplorer.com/wallet/#screen=api).

See personal API key usage limits below:

    Requests per second: 10
    Max number of transactions/operations in response: 1000
    Max allowed timestamp age: 1 year

# API Index

## Supported chains

Binplorer exposes the same endpoints and API Keys for all explorers [Ethereum Mainnet](https://ethplorer.io), [BNB Chain explorer](https://binplorer.com), [Blast explorer](https://blastplorer.info), [Linea explorer](https://lineaplorer.build) and testnets at different base addresses.
>For the blockchains other than Ethereum, consider ETH as it's own gas token in endpoints and responses. (BNB for BNB Chain, etc)


Network | Address
--------|--------
**BNB Chain** | https://api.binplorer.com/
**Ethereum Mainnet** | https://api.ethplorer.io/
Ethereum Testnet Sepolia |https://sepolia-api.ethplorer.io/
Ethereum Testnet Holesky |https://holesky-api.ethplorer.io/
Ethereum Testnet Hoodi |https://hoodi-api.ethplorer.io/
**Linea chain Mainnet** | https://api.lineaplorer.build/
**Blast L2 Mainnet** | https://api.blastplorer.info/
Deprecated networks:
~~Ethereum Testnet Goerli~~ | ~https://goerli-api.ethplorer.io/~


## API Methods

An API token must be provided in the `apiKey` URL parameter for all methods.

* [getLastBlock](#get-last-block)
* [getTokenInfo](#get-token-info)
* [getAddressInfo](#get-address-info)
* [getTxInfo](#get-transaction-info)
* [getTokenHistory](#get-last-token-operations)
* [getAddressHistory](#get-last-address-operations)
* [getAddressTransactions](#get-address-transactions)
* [getTop](#get-top)
* [getTopTokens](#get-top-tokens)
* [getTopTokenHolders](#get-top-token-holders)
* [getTokensNew](#get-new-tradable-tokens)

## Errors

* [Error response](#error-response)
* [Error codes](#error-codes)

***

### Get last block

Returns the number of the last processed block on the chain.

**Request**

    /getLastBlock

***Response***

    {
        lastBlock:     # last scanned block number,
    }

**Examples**

Request:

    /getLastBlock?apiKey=freekey
Response:

    {
        lastBlock: 9553012
    }
***

### Get token info

Returns information about a token defined by its contract address.

**Request**

    /getTokenInfo/{address}

**Response**

    {
        address:             # token address,
        totalSupply:         # total token supply,
        name:                # token name,
        symbol:              # token symbol,
        decimals:            # number of significant digits,
        price: {             # token price (false, if not available),
            rate:            # current price in currency,
            currency:        # token price currency (USD),
            diff:            # 24 hours rate difference (in percent),
            diff7d:          # 7 days rate difference (in percent),
            diff30d:         # 30 days rate difference (in percent),
            marketCapUsd:    # market cap (USD),
            availableSupply: # available supply,
            volume24h:       # 24 hours volume,
            ts:              # last rate update timestamp,
        },
        owner:               # token owner address,
        contractInfo: {      # token's contract data
           creatorAddress:   # contract creator address,
           creationTransactionHash: # contract creation transaction hash,
           creationTimestamp:       # contract creation timestamp
        },
        countOps:            # total count of token operations,
        txsCount:            # total number of transactions with token address,
        totalIn:             # total amount of incoming tokens,
        totalOut:            # total amount of outgoing tokens,
        transfersCount:      # total number of token operations,
        ethTransfersCount:   # [optional] total number of ethereum operations,
        holdersCount:        # total numnber of token holders,
        issuancesCount:      # total count of token issuances,
        image:               # [optional] token image url,
        website:             # [optional] token website url,
        lastUpdated:         # last updated timestamp,

    }

**Examples**

Request:

    /getTokenInfo/0xf3db5fa2c66b7af3eb0c0b782510816cbe4813b8?apiKey=freekey
Response:

    {
        address:             "0xf3db5fa2c66b7af3eb0c0b782510816cbe4813b8",
        totalSupply:         "250000000000",
        name:                "Everex",
        symbol:              "EVX",
        decimals:            "4",
        price: {
            rate:            0.230116419553,
            currency:        'USD',
            diff:            -4.16,
            diff7d:          -22.43,
            diff30d:         -3.7029295574431,
            marketCapUsd:    5223642.7238531,
            availableSupply: 22700000,
            volume24h:       962488.940022787
            ts:              1582883824
        },
        owner:               "0x73fdd81b897edae0dd8323958982dc4da50f470d",
        countOps:            102917,
        transfersCount:	     102917,
        holdersCount:        6625,
        issuancesCount:      0,
        lastUpdated:         1582883592
    }
***

### Get address info

Returns information about an address.

**Request**

    /getAddressInfo/{address}?token={contract address}

Additional parameters:

    token: {contract address}   # The response includes balances for all tokens in posession by the address, if any. To provide entries only for some token or tokens, specify them in the request URL.
    showETHTotals: [true|false] # To add the total values of incoming and outgoing transactions for each token, set `showETHTotals` to `true`. Values are provided in **ETH**.
    showTxsCount: [true|false] # To add the total number of incoming and outgoing transactions for address, set `showTxsCount` to `true`.

**Response**

    {
        address: # address,
        ETH: {   # [optional] ETH specific information,
            price: { # ETH current price information
                rate:     # current rate,
                currency: # token price currency (USD),
                diff:     # 24 hours rate difference (in percent),
                diff7d:   # 7 days rate difference (in percent),
                diff30d:  # 30 days rate difference (in percent),
                marketCapUsd:    # market cap (USD),
                availableSupply: # available supply,
                volume24h:       # 24 hours volume,
                ts:              # last rate update timestamp
            },
            balance:    # ETH balance (integer, may be slightly inaccurate on huge numbers),
            rawBalance: # balance in wei, as a string,
            totalIn:    # total incoming ETH value (showETHTotals parameter should be set to get this value),
            totalOut:   # total outgoing ETH value (showETHTotals parameter should be set to get this value)
        },
        contractInfo: {  # exists if the address is a contract
           creatorAddress:  # contract creator address,
           creationTransactionHash: # contract creation transaction hash,
           creationTimestamp:       # contract creation timestamp
        },
        tokenInfo:  # exists if the specified address is a token contract address (same format as token info),
        tokens: [   # [optional] list of tokens in possession by the address
            {
                tokenInfo:  # token data (same format as token info),
                balance:    # token balance (integer, may be slightly inaccurate on huge numbers),
                rawBalance: # exact token balance, as a string,
                totalIn:    # total incoming token value,
                totalOut:   # total outgoing token value
            },
            ...
        ],
        countTxs:    # [optional] total number of incoming and outgoing transactions (including contract creation)
    }

**Examples**

Request:

    /getAddressInfo/0xff71cb760666ab06aa73f34995b42dd4b85ea07b?apiKey=freekey

***

### Get transaction info

Returns information about a transaction.

**Request**

    /getTxInfo/{transaction hash}

***Response***

    {
        hash:               # transaction hash,
        timestamp:          # transaction block creation time,
        blockNumber:        # transaction block number,
        confirmations:      # number of confirmations,
        success:            # true if there were no errors during transaction execution,
        transactionIndex:   # index of the transaction within the block (zero-based)
        nonce:              # transaction nonce, number of previous transactions sent from the sender address
        from:               # sender's address
        to:                 # recipient's address, or null if contract creation
        value:              # transaction value in the native network token (ETH, BNB, etc.)
        rawValue:           # transaction value in the smallest unit of the native token (wei, gwei, etc.), as a string
        input:              # transaction input data (hex-encoded), usually contract call data
        gasLimit:           # maximum gas provided for this transaction
        gasPrice:           # gas price set for this transaction (in the smallest unit of the native token per gas)
        gasUsed:            # actual gas used by this transaction
        methodId:           # 4-byte function selector (first 4 bytes of Keccak-256 hash of function signature)
        functionName:       # human-readable function signature, if decodable (exactly as declared in the contract source code, e.g.         
                              "transfer(address,uint256)")
        creates:       # address of created contract, if available,
        logs: [        # event logs
            {
                address: # log record address,
                topics:  # log record topics,
                data:    # log record data
            },
            ...
        ],
        operations: [  # list of token operations for this transaction
            {
                # Same format as /getTokenHistory
            },
            ...
        ]
    }

**Examples**

Request:

    /getTxInfo/0x6aa670c983425eba23314459c48ae89b3b8d0e1089397c56400ce2da5ece9d26?apiKey=freekey
***

### Get last token operations

Returns a list of the last operations on a token.

**Request**

    /getTokenHistory/{address}

Additional params

    type: [**transfer**|mint|burn]         # Show operations only of specified type.
    limit: {int}                           # Maximum number of operations to show. Can not be more than 1000, the default is 10.
    timestamp: {Unix timestamp}            # Starting offset for listing operations.

**Response**

    {
        operations: [
            {
                timestamp:       # operation timestamp,
                transactionHash: # transaction hash,
                tokenInfo:       # token data (same format as token info),
                type:            # operation type (transfer, mint, or burn),
                address:         # operation target address, if available,
                from:            # source address, if two addresses were involved,
                to:              # destination address, if two addresses were involved,
                value:           # operation value
            },
            ...
        ]
    }
**Examples**

Show last 10 operations across all available tokens:

    /getTokenHistory?apiKey=freekey

Show last 5 transfers for token at address 0xff71cb760666ab06aa73f34995b42dd4b85ea07b:

    /getTokenHistory/0xff71cb760666ab06aa73f34995b42dd4b85ea07b?apiKey=freekey&type=transfer&limit=5
***

### Get last address operations

Returns a list of the last operations involving an address.

**Request**

    /getAddressHistory/{address}
    type: [**transfer**|mint|burn]         # Show operations only of specified type.
    limit: {int}                           # Maximum number of operations to show. Can not be more than 1000, the default is 10.
    timestamp: {Unix timestamp}            # Starting offset for listing operations.


Additional parameters

    token: {contract address}         # Show operations with only the specified token.
    type: [**transfer**|mint|burn]        # Show operations only of specified type.
    limit: {int}                      # Maximum number of operations to show. Can not be more than 1000, the default is 10.
    timestamp: {Unix timestamp}       # Starting offset for listing operations.

**Response**

    {
        operations: [
            {
                timestamp:       # operation timestamp,
                transactionHash: # transaction hash,
                tokenInfo:       # token data (same format as token info),
                type:            # operation type (transfer, mint, burn),
                address:         # operation target address, if available,
                from:            # source address, if two addresses were involved,
                to:              # destination address, if two addresses were involved,
                value:           # operation value
            },
            ...
        ]
    }
**Examples**

Show last transfers for address 0x1f5006dff7e123d550abc8a4c46792518401fcaf:

    /getAddressHistory/0x1f5006dff7e123d550abc8a4c46792518401fcaf?apiKey=freekey&type=transfer
***

### Get address transactions

Returns list of transactions for a specified address.

**Request**

    /getAddressTransactions/{address}

Additional params

    limit: {int}                     # Maximum number of operations to show. Can not be more than 1000, default is 10.
    timestamp: {Unix timestamp}      # Starting offset for listing transactions.
    showZeroValues: [true|**false**] # Show transactions with zero ETH value.

**Response**

    [
        {
            timestamp:       # operation timestamp
	        from:            # source address, if two addresses were involved,,
	        to:              # destination address, if two addresses were involved,
            hash:            # transaction hash,
            value:           # transaction value in ETH,
            rawValue:        # transaction value in wei, as a string,
            usdPrice:        # ETH price in USD at the moment of transaction, precise to 4 decimal places
            usdValue:        # transaction value in USD, precise to 4 decimal places,
            input:           # input data,
            success:         # true if the transaction was completed, false otherwise
        },
    ]
**Examples**

    /getAddressTransactions/0xb297cacf0f91c86dd9d2fb47c6d12783121ab780?apiKey=freekey
***

### Get top

Get the top tokens sorted by one of the available criteria.

**Request**

    /getTop

Additional parameters

    criteria: {criterion} # Sort tokens by `trade` - trade volume, `cap` - capitalization, or `count` - total operations. The default is `trade`.
    limit: {int}          # Maximum number of entries to show. Can not be more than 50, default is 50.

**Response**

    {
        tokens: [
            {
                # token data (same format as token info),
                # token data by criteria and period,
            },
            ...
        ]
    }

**Examples**

Shows top 50 tokens by capitalization:

    /getTop?apiKey=freekey&criteria=cap
***

### Get top tokens

Shows top 50 most active tokens for the last 30 days:

**Request**

    /getTopTokens

**Response**

    {
        tokens: [
            {
                # token data (same format as token info)
            },
            ...
        ]
    }

**Examples**

    /getTopTokens?apiKey=freekey
***

### Get top token holders

Returns information about addresses holding the most of a token.

**Request**

    /getTopTokenHolders/{address}

Additional params

    limit: {int} # Maximum number of holders to show. Can not be more than 1000 for a private key, or 100 for `freekey`, default is 10.

**Response**

    {
        holders: [
            {
                address:    # address of the holder,
                rawBalance: # exact token balance, as a string,
                balance:    # token balance as float,
                share:      # share of the holder in percent
            },
            ...
        ]
    }

**Examples**

Shows top 100 token holders:

    /getTopTokenHolders/0xf3Db5Fa2C66B7aF3Eb0C0b782510816cbe4813b8?apiKey=freekey&limit=100
***

### Get new tradable tokens

Returns an array containing up to 100 new tradable tokens sorted by creation time.

> Available for Ethereum Mainnet only

**Request**

    /getTokensNew

**Response**

    [
        {
            address:             # token address,
            totalSupply:         # total token supply,
            name:                # token name,
            symbol:              # token symbol,
            decimals:            # number of significant digits,
            price: {             # token price (false if not available)
                rate:            # current rate,
                currency:        # token price currency (USD),
                diff:            # 24 hours rate difference (in percent),
                diff7d:          # 7 days rate difference (in percent),
                diff30d:         # 30 days rate difference (in percent),
                marketCapUsd:    # market cap (USD),
                availableSupply: # available supply,
                volume24h:       # 24 hours volume,
                ts:              # last rate update timestamp
            },
            owner:               # token owner address,
            countOps:            # total count of token operations,
            txsCount:            # total number of transactions with token address,
            totalIn:             # total amount of incoming tokens,
            totalOut:            # total amount of outgoing tokens,
            transfersCount:      # total number of token operations,
            ethTransfersCount:   # [optional] total number of ethereum operations,
            holdersCount:        # total numnber of token holders,
            issuancesCount:      # total count of token issuances,
            website:             # [optional] token website url,
            lastUpdated:         # last update timestamp,
            added:               # timestamp when the token was added
        },
        . . .
    ]

**Examples**

    /getTokensNew?apiKey=freekey
***

### Error response
    {
        error: {
            code:    # error code (integer),
            message: # error message
        }
    }

### Error codes

|Code	|Message	|HTTP Status	|
|---	|---	|---	|
|	|	|	|
|	|**Authentication**	|	|
|1	|Invalid API Key	|401	|
|133	|API key temporarily suspended. Contact support.	|403	|
|135	|Method disabled for this API key	|403	|
|136	|getAddressHistory with token filter disabled for this API key	|403	|
|	|	|	|
|	|**System errors**	|	|
|3	|Database connection failed	|503	|
|999	|Internal Error	|503	|
|	|	|	|
|	|**Invalid parameters errors**	|	|
|101	|Missing transaction hash	|400	|
|102	|Invalid transaction hash format	|400	|
|104	|Invalid address format	|406	|
|108	|Invalid timestamp	|406	|
|109	|Invalid limit	|406	|
|111	|Address is required	|400	|
|150	|Address is not a token contract	|400	|
|404	|Transaction not found	|404	|
|	|	|	|
