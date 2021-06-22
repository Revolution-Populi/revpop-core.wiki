
## Requirements

* You need to register an account on the RevPop blockchain.  
  See instructions on how to register an account [here](https://github.com/Revolution-Populi/revpop-core/wiki/How-to-register-an-account-on-the-RevPop-blockchain).
* You’ll need some RVP in the account to pay for the registration fee (10,000 Test RVP tokens will be provided automatically right after registration).
* You’ll need the executable binary file which can be used natively with the Linux Operating System (which means you’ll need Linux on your PC, or you can use a Linux virtual machine from a cloud services provider), or you can just run a Docker container on Windows or Mac or Linux (see details [here](https://github.com/Revolution-Populi/revpop-core/blob/master/README.md)). A native Windows build will be provided in the future.
* You’ll also need Lifetime Member (LTM) status (see instructions below).
* Please also see instructions on how to vote [here](https://github.com/Revolution-Populi/revpop-core/wiki/How-to-vote).

## Block Producer (Active Witness) Duties

* You’ll need to be a reliable block producer (your node should work consistently without internet outages or system crashes & you’ll of course need be a responsible community member to help run the system honorably)
* You’ll be participating in the automated active witness election (commit/reveal mechanism)

## Step-by-step instructions

### 1. Run the Witness/Full Node on the Network
You need to first run the witness node without any block production and connect it to the P2P network. Use the following command for both Linux and Docker (in Docker you can find the executable binary file here `/usr/local/bin/witness_node`)

```sh
$ programs/witness_node/witness_node --rpc-endpoint 127.0.0.1:8090
```

This command opens an RPC port 8090 for localhost so that you can later connect the CLI wallet with it. After the network is synced and periodically receives new blocks from other participants, you can go on to the next step.

### 2. Create a CLI Wallet

You now open up the cli_wallet. The following command connects to your plain Witness (Fill) node (in Docker you can find the executable binary file here `/usr/local/bin/cli_wallet`):

```
$ programs/cli_wallet/cli_wallet -s ws://127.0.0.1:8090
```

After you’ve launched the wallet successfully, the first thing to do is to set up a password for the newly created wallet prior to importing any private keys. Use the cli_wallet interface to enter the following:

`set_password`

example:
```
new >>> set_password <password>
set_password <password>
null
locked >>>
```

`unlock`

example:
```
locked >>> unlock "<password>"
unlock "<password>"
null
unlocked >>>
```

Your wallet is now created.

### 3. Import your Account (and funds) into CLI Wallet

To gain access to the blockchain, you import your account name and your test RVP balance into the CLI wallet by entering your account name with your “owner” key and also by entering your account name with your “active” key as follows:

`import_key`

example:
```
>>> import_key <accountname> <owner wif key>
true
>>> import_key <accountname> <active wif key>
true
```

You can check to see that everything is okay:

`list_my_accounts` and `list_account_balances`

example:
```
>>> list_my_accounts
[{
    "id": "1.2.15",
    ...
    "name": <accountname>,
    ...
]
>>> list_account_balances <accountname>
XXXXXXX RVP
```

Both keys can be obtained in the WebWallet. You need to log in to your account and follow the link:  
`https://testnet.revolutionpopuli.com/account/<YOUR-ACCOUNT-NAME>/permissions`

Both keys -- active key and owner key -- can be obtained from this link; note the tab switch in the upper-left corner (“Active Permissions | Owner Permissions”).



To get your private key, click on the public key, and then confirm that you would like to see the private key (the “Show” button).


As an added safety measure, in order to see your private key, you will also be required to enter your WebWallet password.


### 4. Upgrade your Account to a Lifetime Member

Since only lifetime members can become witnesses, you must first upgrade to lifetime member status. This step has a lifetime-upgrade fee (in test RVP tokens for now):

In the cli_wallet interface: 

`upgrade_account`

example:
```
>>> upgrade_account <accountname> true
{
  "ref_block_num": 130,
  "ref_block_prefix": 3692461913,
  "expiration": "2021-06-17T20:04:45",
  "operations": [[
      4,{
        "fee": {
          "amount": 579131307,
          "asset_id": "1.3.0"
        },
        "account_to_upgrade": "1.2.71",
        "upgrade_to_lifetime_member": true,
        "extensions": []
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "1f15205d9c34a031e9a8974800ea012012afb7ab3a97eb1852e0eede29c661023e0d6969e0b57a9b899581d5afe3dacb82136239735398bf63b7eeda170fa9720b"
  ]
}
```

The above is just an example of the output you might get.

### 5. Registering a New Witness (become a witness)

To become a witness and be able to produce blocks, you first need to create a witness object that can be voted on. You may also include a link to your social media account, or a Google document (or whatever) to show why you should be elected (represented below by "http://<url-proposal>"). This can be blank for now, though we encourage people to provide some link to convince people to elect them.

In the cli_wallet interface:

`create_witness`

example:
```
>>> create_witness <accountname> "http://<url-proposal>" true
{
    "ref_block_num": 139,
    "ref_block_prefix": 3692461913,
    "relative_expiration": 3,
    "operations": [[
    21,{
    "fee": {
        "amount": 0,
        "asset_id": "1.3.0"
    },
    "witness_account": "1.2.16",
    "url": "url-to-proposal",
    "block_signing_key": "<PUBLIC KEY>",
    "initial_secret": "00000000000000000000000000000000000000000000000000000000"
    }
]
    ],
    "signatures": [
        "1f2ad5597af2ac4bf7a50f1eef2db49c9c0f7616718776624c2c09a2dd72a0c53a26e8c2bc928f783624c4632924330fc03f08345c8f40b9790efa2e4157184a37"
    ]
}
```

The above is just an example of the output you might get by creating a witness.

Your witness is now registered; but it can’t produce blocks yet because nobody has voted on it. 

You can also see the current list of block producers (active_witnesses) with the following command:

`get_global_properties`

example:
```
>>> get_global_properties
{
    "active_witnesses": [
"1.6.0",
"1.6.1",
"1.6.2",
"1.6.3",
"1.6.4",
"1.6.5",
"1.6.7",
"1.6.8",
"1.6.9"
    ],
    ...
```

### 6. Voting

Now you can vote for yourself if you'd like to. You can vote all of the shares in your account <accountname> in favor of your new witness. The votes will include your balance plus any cash back rebates you may get as a result of Lifetime Member status.

`vote_for_witness`

example:
```
>>> vote_for_witness <accountname> <accountname> true true
```

Votes are tallied once per hour at the beginning of each maintenance interval.

You can check when the next maintenance interval will occur by typing the command `get_dynamic_global_properties` and viewing “next_maintenance_time” field.

After the next maintenance interval has passed, run `get_global_properties` again and you can see if your new witness has been voted in.

So, in short, you need to wait until the next maintenance interval until you can see votes that have been cast for your witness node.

### 7. Configuration of the Witness Node

You need to find two values for running the witness node. First, type the command `get_witness` and then find two items:
* the id (i.e. witness-id) which is displayed in `get_global_properties` when the witness is voted in.
* signing_key (i.e. private-key) which you’ll use to look up the corresponding private key later.

`get_witness`

example:
```
>>> get_witness <accountname>
{
    [...]
    "id": "1.6.10",
    "signing_key": "GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8",
    [...]
}
```

Once you have both values, run `dump_private_keys` which lists the public-key private-key pairs to find the private key for your witness node.

**`dump_private_keys` will display your keys unencrypted on the terminal! Don’t do this with someone looking over your shoulder!**

`dump_private_keys`

example:
```
>>> dump_private_keys
[[
    ],[
"GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8",
"5JGi7DM7J8fSTizZ4D9roNgd8dUc5pirUe9taxYCUUsnvQ4zCaQ"
    ]
]
```

You will need to locate the correct key pair because several key pairs will appear in the list. To do this, find the pair with the signing_key output from the get_witness command above and notate it (you’ll need this key to re-launch your witness node per below instructions).

Now you need to start the witness node, so shut down the wallet (ctrl-d), and shut down the witness (ctrl-c). 

Now re-launch the witness node, using the new witness id (from the “get_witness “output) and its keypair (which you’ve already found from the list of pairs from the `dump_private_keys` instructions above). You will run this command from the terminal (make sure to use YOUR witness id & YOUR key pair -- the id and key pair below are just for example purposes):

```sh
$ ./witness_node --rpc-endpoint=127.0.0.1:8090 \
                --witness-id '"1.6.10"' \
                --private-key '["GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8", "5JGi7DM7J8fSTizZ4D9roNgd8dUc5pirUe9taxYCUUsnvQ4zCaQ"]'
```

Alternatively, you can also add these lines into your config.ini:

<pre>
witness-id = "1.6.10"
private-key = ["GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8","5JGi7DM7J8fSTizZ4D9roNgd8dUc5pirUe9taxYCUUsnvQ4zCaQ"]
</pre>

Please note that if you choose to use config.ini, you’ll just need to run the following command:

```sh
$ ./witness_node --rpc-endpoint=127.0.0.1:8090
```

To check to see that everything works, you can monitor the output of the `witness_node`, and you should see the confirmation of block production signed by your witness node:
<pre>
Witness 1.6.10 production slot has arrived; generating a block now...
Generated block #367 with timestamp 2021-06-08T20:46:30 at time 2021-06-08T20:46:30
</pre>


