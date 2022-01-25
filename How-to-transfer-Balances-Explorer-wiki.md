# **Balance Transfers**
Balance transfers are used to send balance from one account to another account. To start transferring balances, we will begin by using [AXIA-JS Apps](https://apps.test.axiacoin.network/?rpc=wss%3A%2F%2Fwss.test.axiacoin.network#/accounts). This guide assumes that you've already [created an account](https://github.com/iamAbasu7/AXIA-wiki/wiki/Create-Account-Explorer-wiki) and have some funds that are ready to be transferred.
## AXIA-JS Apps

> NOTE: In this walkthrough we will be using the AXIA network.
> If you would like to switch to a different network, you can change it by clicking the top
> left navigation dropdown and selecting a different network.

Let's begin by opening [AXIA-JS Apps](https://apps.test.axiacoin.network/?rpc=wss%3A%2F%2Fwss.test.axiacoin.network#/accounts). There are two ways to make a balance transfer:

1. By using the "Transfer" tab in the "Accounts" dropdown (located on the top navigational menu).
2. Clicking the "send" button while in the "Accounts" page.

### Using the Transfer Tab

Click on the "Transfer" tab in the "Accounts" dropdown.

![transfer](https://github.com/iamAbasu7/AXIA-wiki/blob/master/transfer.png)

Now a modal window will appear on the page. The modal asks you to enter 3 inputs:

- "send from account": Your account with funds that you will send from.
- "send to address": The address of the account that will receive the funds.
- "amount": The amount of tokens you will transfer.

The "existential deposit" box shows you the **minimum amount of funds you must keep in the account
for it to remain active.**
![bal_transfer](https://github.com/iamAbasu7/AXIA-wiki/blob/master/transfer_bal.png)

After setting your inputs correctly, click the "Make Transfer" button and confirm. Once the transfer
is included in a block you will see a green notification in the top-right corner of your screen.
![qued](https://github.com/iamAbasu7/AXIA-wiki/blob/master/authorize_trans.png)
After that you have to give the password of your account to authorize the transaction. Then click on "Sign and Submit". Within few second the amount will be transferred from your account to another account.

![final](https://github.com/iamAbasu7/AXIA-wiki/blob/master/transfer4.png)