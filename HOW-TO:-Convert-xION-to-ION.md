ION 3.0 deploys the Zerocoin protocol. “Zero knowledge proofs” provide robust privacy by obscuring the source of coins in a transaction.  This new feature brings increases anonymity to ION.  If you do not wish to hold xION you can easily convert it back to ION in your QT wallet.

xION automint features can be found under Settings - Options<br>
From here you can disable the XION automint feature or you can change the percentage of autominted xION

![](https://i.gyazo.com/baf5dd08692306ceb1509f729a967c6d.png)

You can also disable automint or change the percentage of autominted xION in ioncoin.conf.
Edit your ioncoin.conf and add the following two lines

> zeromintpercentage=0

> enablezeromint=0

You can determine if you wallet has a xION balance by looking at the overview tab 

![xION](https://i.gyazo.com/eabd44b7e5df98ba0727cd16102ad66d.png)

If you do have a xION balance and would like to convert it back to ION you can do so at anytime.

* Generate a new receive address for ION under the receive tab. I gave the address a label of xION just to keep track of the transaction. However it is not necessary to do so.

![](https://i.gyazo.com/7527b529feb342fedd08a98a7fca54fa.png)

* Under the Privacy tab input the address that was just generated into the Pay To field.

![Privacy](https://i.gyazo.com/b34f2ca9bd522e103e527d0f663c7899.png)

* Ensure you have the correct address and amount that you would like to convert and hit the Spend Zerocoin button

![](https://i.gyazo.com/7ebd876b1da9ab5b071d304f996e6dec.png)

If your wallet is locked sending xION will require you to input your password. After that you will get a confirmation window. Double check that the address and the amount are correct

![](https://i.gyazo.com/f143725183b4d41423377abcea059cbc.png)

After the transaction is confirmed your xION will not be ION

![](https://i.gyazo.com/eac82ea90149e0cd99bc993c4ffe1200.png)
