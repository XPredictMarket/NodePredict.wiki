# X predict market DAPP Test Guideline

1.  Install the PolkadotJS and create an account. Change the Encryption type to sr25519, or change network to 【Allow use on any chain】.

    https://polkadot.js.org/extension/

    ![img](./images/01.png)

2.  X Predict market DAPP: https://test-app.x-predict.com/

    ![img](./images/02.png)

    Tip: If you need to quickly pass the verification, you can select [uat node] to create a proposal, and then you can use Alice account to operate the proposal. Please refer to the instructions below.

    ![img](./images/03.png)

    ![img](./images/04.png)

3.  Choose your account

    ![img](./images/05.png)

4.  Switch to wallet page and click [get test currency] to get test currency

    ![img](./images/06.png)

5.  Switch to [create proposal] to create a proposal

    ![img](./images/07.png)

6.  If it is successfully created, it will automatically jump to the details page. Please wait for node verification (if it is created by the uat node, remember the ID of the Market, and then go to PolkadotJS APP to approve the verification using Alice account).

    ![img](./images/08.png)

7.  [uat node] Set Types

    Copy the types and paste it to polkadotjs DAPP -> Setting ->Developer, then click [save]

    -   Types URL:

        https://github.com/XPredictMarket/NodePredict#types

    -   polkadotjs DAPP:

        https://polkadotjs.x-predict.com/?rpc=wss%3A%2F%2Ftestnet.x-predict.com#/settings/developer

    ![img](./images/09.png)

8.  [uat node] Methods of Auditing Market

    Switch to [developer -> Sudo -> proposals ->setStatus]

    Perform the proposal [FormalPrediction] audit operation

    https://polkadotjs.x-predict.com/?rpc=wss%3A%2F%2Ftestnet.x-predict.com#/sudo

    ![img](./images/10.png)

9.  Choose Alice Account

    ![img](./images/11.png)

10. when submission succeeded, go back to the proposal page and choose your favorite answer to Buy or Sell

    ![img](./images/12.png)

11. proposal buy

    ![img](./images/13.png)

12. There are two situations with the Sell

    1.  During the voting period, users can sell their chips according to their own will

    2.  At the end of the proposal, those who guess the right result also redeem their prize through the Sell

    ![img](./images/14.png)

13. Add liquidity

    ![img](./images/15.png)

    ![img](./images/16.png)

14. Retrieve liquidity. Users can only retrieve liquidity at the end of the proposal

    ![img](./images/17.png)

15. Result uploading

    [uat node] can upload the result through sudo authority using Alice account.

    [test node] should wait for the verification node to upload the result.

    -   Step 1, find the proposal ID.

        ![img](./images/18.png)

    -   Step 2, the option currencyId in polkadotjs.org/app

        https://polkadotjs.x-predict.com/?rpc=wss%3A%2F%2Ftestnet.x-predict.com#/chainstate

        ![img](./images/19.png)

        As shown below, 5 corresponds to the currencyId of the first option of the proposal, 6 corresponds to the currencyId of the second option of the proposal.

        ![img](./images/20.png)

    -   Step 3, change the proposal status to [WaitingForResults]

        ![img](./images/21.png)

    -   Step 4, upload the proposal result, select sudo module -> couple -> setResult then enter the proposal ID and currencyId, click submit sudo, then we can select Alice account to upload the result.

        ![img](./images/22.png)

        The proposal status then transforms into end

        ![img](./images/23.png)
