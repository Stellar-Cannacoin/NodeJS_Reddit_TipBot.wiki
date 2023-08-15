# Usage
The NodeJS_Reddit_TipBot provides several commands and features to facilitate cryptocurrency tipping on Reddit. This guide will walk you through the available commands, their syntax, and provide an overview of the various features supported by the tip bot.

***

## Comment Commands
Commands available in the comment section of posts
  
### Tip Command
The `!canna` command allows you to tip a specific amount of CannaCoin to another Reddit user. To use this command, simply reply to the user's comment with the following syntax:

- `!canna {amount}`: The amount of CannaCoin you want to tip to the user.

Example: `!canna 420.69`  
__If a user dosent have a account when tipped, one will be created on auto__
  
***

## Message Commands 
Commands only available through private messaging

### Balance Command
The `balance` command allows you to get your current tipbot balance, by messaging the the tipbot. To use this command, simply create a new message to the tipbot with the following syntax:

- `balance`: Get tipbot balance.

Example: `balance`

### Send Command
The `send` command allows you to send funds to a Reddit user, using messages. To use this command, simply create a new message to the tipbot with the following syntax:

- `send {amount} {u/reddit_username}`: Send funds to a Reddit user.

Example: `send 1 u/reddit_username`

  

The `send` command allows you to withdraw funds to external wallet. To use this command, simply create a new message to the tipbot with the following syntax:

- `send {amount} {address}`: Withdraw funds from tipbot to stellar wallet.

Example: `send 1 GABC`
  
### Deposit Command
The `deposit` command allows you to get instructions on how to deposit to the tipbot. To use this command, simply create a new message to the tipbot with the following syntax:

- `deposit`: Get deposit intstructions

Example: `deposit`

### Withdraw Command
The `withdraw` command allows you to your linked Stellar wallet with the following syntax:

- `withdraw {amount}`: Withdraw funds from tipbot to linked stellar wallet.

Example: `withdraw 1`

### Flair Command
The `flair` command to enable/disable custom flairs on your user account based on your Reddit user with the following syntax:
Note: Flairs will auto-update every 24 hours or every time you use the `balance` command.

- `flair {enable/disable} {karma/balance}`: To set your flair

Example: `flair enable balance` - Set balance flair

Example: `flair enable karma` - Set karma flair

Example: `flair disable` - Disable flair

### Link Command
The `link` will let you link your Reddit to an external wallet. You can invoke it by the following syntax:

- `link {wallet}`: Get tipbot help manual

Example: `link GAC5ZMZW...`
  
### Help Command
The `help` command will send you the help manual. You can invoke it by the following syntax:

- `help`: Get tipbot help manual

Example: `help`

***

## Examples
  
### Return user balance
Send a new message to the user: `Canna_Tips`  
Subject: `optional`  
Body: `balance`    

### Send funds to Reddit user
Send a new message to the user: `Canna_Tips`  
Subject: `optional`  
Body: `send 1 u/reddit_username`  

  
### Withdraw funds
Send a new message to the user: `Canna_Tips`  
Subject: `optional`  
Body: `send 1 GABC`  
