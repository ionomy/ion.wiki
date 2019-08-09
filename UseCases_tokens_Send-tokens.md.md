# Use Cases, Scenario’s, Walkthroughts - for tokens

[back to main page](https://github.com/ionomy/ion/wiki/Tokens)

## Case "Send tokens"

**Scenario**: Perform basic operations with tokens

**Feature**: Sending tokens

**Actor**: Any user

**Summary**:

When sending tokens, a user needs to specify the tokengroup ID, the recipient ION address and the amount of tokens to send. (At the moment, coin control isn't implemented.)

- While the precision of regular ION transactions is 8 decimals after the decimal separator (which is the same as with Bitcoin), a token
creator can specify how many decimals after the decimal separator he wants for his token group. DarkMatter for example knows a 13
decimal precision after the decimal separator.
- The tokengroup ID is a unique identifier that is linked to a token group. For more information on linking tokengroup ID's to token names
and token tickers, see the case "[View information related to a token group](UseCases_tokens_View-token-information.md)".

The command to use is: `sendtoken [TOKENGROUPID] [IONADDRESS] [AMOUNT]`

**Preconditions**: 

- The user must have tokens to send

**Steps**: 

If you do not know the tokengroup ID of the token you want to send, one way to find the tokengroup ID:
```
$ tokeninfo ticker XDM
[
  {
    "groupIdentifier": "tion1zv08wr3jqdyqp03vwhq6v4jccyzxqvc0vlyacfcpmtmxuygj2fgsszyfkxj",
    "txid": "9e071b2647f40f937b9f688a16a7e5919106e12fb344a1cf7ec63c76e1be62c7",
    "ticker": "XDM",
    "name": "DarkMatter",
    "decimalPos": 13,
    "URL": "https://raw.githubusercontent.com/ioncoincore/ATP-descriptions/master/ION-testnet-XDM.json",
    "documentHash": "f5125a90bde180ef073ce1109376d977f5cbddb5582643c81424cc6cc842babd",
    "status": [
    ]
  }
]
```
**Additional options for finding groupid of tokens**  
`$ gettokenbalance`  
`$ tokeninfo all`  

Send the token:
```
# Send 0.1234567890123 XDM to address g5LvnLSdmGJW97fSNYBTu5GgZySY6v9rVv
$ sendtoken tion1zv08wr3jqdyqp03vwhq6v4jccyzxqvc0vlyacfcpmtmxuygj2fgsszyfkxj g5LvnLSdmGJW97fSNYBTu5GgZySY6v9rVv 0.1234567890123
f12de18eda9d9764152f884bb0d32fd14607b2baa86ddda29679b91c3bc7118c
```

**Postconditions**:

- The tokens have been send to the recipient
- When needed, fees are paid automatically

**Related use cases**:

- Case "[View information related to a token group](UseCases_tokens_View-token-information.md)"