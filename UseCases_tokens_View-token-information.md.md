# Use Cases, Scenario’s, Walkthroughts - for tokens

[back to main page](https://github.com/ionomy/ion/wiki/Tokens/)

## Case "View information related to a token group"

**Scenario**: Perform basic operations with tokens

**Feature**: Viewing token information

**Actor**: Any user

**Summary**:

Tokens are referred to by their tokengroup identification number: a unique number that is a bech32 encoded representation 
of data that uniquely defines the token creation parameters. These parameters are:
- The token group creation transaction (the token root)
- The token group description (taken from the token creation transaction)
- The token group flags (currenlty only the flag 'management tokens' is used)

The commands to see the parameters that define the token, use the command `tokeninfo`:
- `tokeninfo all`: displays a full overview of tokengroups.
- `tokeninfo list`: displays a full list of ticker/tokengroup ID pairs.
- `tokeninfo stats`: display statistics about tokengroups.
- `tokeninfo ticker [TICKER]`: display all information on the token identified by this ticker.
- `tokeninfo name [TOKENNAME]`: display all information on the token identified by this token name.
- `tokeninfo groupid [TOKENGROUPID]`: display all information on the token identified by tokengroup ID.

**Preconditions**: 

No preconditions to use this command.

**Steps**: 

_Look up the token group information of XDM_

```
$ tokeninfo all
[
   {
    "groupIdentifier": "tion1zudhs0lx",
    "txid": "0000000000000000000000000000000000000000000000000000000000000000",
    "ticker": "ION",
    "name": "Ion",
    "decimalPos": 8,
    "URL": "https://www.ionomy.com",
    "documentHash": "0000000000000000000000000000000000000000000000000000000000000000"
  },
  {
    "groupIdentifier": "tion1zvrt7ka7nd5xuxfqz0q4uffxv94nj6wprvpycvyynz73ghyvle0ssu6h595",
    "txid": "83b985aba8119bd533cbe00d42cfaec25d4563023c7fecf5ea7a78aa34ed8949",
    "ticker": "MAGIC",
    "name": "MagicToken",
    "decimalPos": 4,
    "URL": "https://raw.githubusercontent.com/ioncoincore/ATP-descriptions/master/ION-testnet-MAGIC.json",
    "documentHash": "4f92d91db24bb0b8ca24a2ec86c4b012ccdc4b2e9d659c2079f5cc358413a765"
  },
  {
    "groupIdentifier": "tion1zv08wr3jqdyqp03vwhq6v4jccyzxqvc0vlyacfcpmtmxuygj2fgsszyfkxj",
    "txid": "9e071b2647f40f937b9f688a16a7e5919106e12fb344a1cf7ec63c76e1be62c7",
    "ticker": "XDM",
    "name": "DarkMatter",
    "decimalPos": 13,
    "URL": "https://raw.githubusercontent.com/ioncoincore/ATP-descriptions/master/ION-testnet-XDM.json",
    "documentHash": "f5125a90bde180ef073ce1109376d977f5cbddb5582643c81424cc6cc842babd"
  },
  {
    "groupIdentifier": "tion1zdrdupsksyucmpr7a9gcn5stn0h5m3j26l8k24t52khm5pp9jutssmkpl7v",
    "txid": "f3ee899655c9817bf6a183bf8e252b6fad153ca6a7e9cb70d523d445d87300bb",
    "ticker": "ATOM",
    "name": "Atoms",
    "decimalPos": 0,
    "URL": "https://raw.githubusercontent.com/ioncoincore/ATP-descriptions/master/ION-testnet-ATOM.json",
    "documentHash": "b0425ee4ba234099970c53c28288da749e2a1afc0f49856f4cab82b37f72f6a5"
  },
  {
    "groupIdentifier": "tion1zwgakvjxnx5trszs9lhpp2j5jn9xnt26jvqd5ffvd33pf44xve7sqg8dyar",
    "txid": "680d43bf3e5e7cadd5664651193e9323c65bcba0b6f7a446fede3352e4945101",
    "ticker": "HULK",
    "name": "HulkToken",
    "decimalPos": 0,
    "URL": "https://raw.githubusercontent.com/CeForce/hulktoken/master/hulk.json",
    "documentHash": "367750e31cb276f5218c013473449c9e6a4019fed603d045b51e25f5db29283a"
  },
]

$ tokeninfo groupid tion1zv08wr3jqdyqp03vwhq6v4jccyzxqvc0vlyacfcpmtmxuygj2fgsszyfkxj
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

- The `tokeninfo all` command also returns the special case of the ION native token.
- Tickers and token names provided through the command line are case insensitive.

**Postconditions**:

- The requested information is displayed.

**Related use cases**:

- Case "[Create Management Tokens](UseCases_tokens_Create-Management-Tokens.md)"
- Case "[Find token authorities](UseCases_tokens_Find-token-authorities.md)"
- Case "[View token balance](UseCases_tokens_Token-balance.md)"