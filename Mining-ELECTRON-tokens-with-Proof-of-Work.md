**Mining Proof of Work Electron (ELEC) tokens on ION blockchain**

PoS and PoW are network algorithms and processes of coin minting to which all node operators must adhere for continued participation on the network. ION coin switched to the X11 algorithm at block 176000 when the crossover fork happened and version 5.0.0 of ION core then became the protocol to follow.

With the rebase to DASH as well as added improvements from other codebases, the ION network that was before a pure PoS system (after the initial PoW stage early in the blockchain), the system is now PoW/PoS hybrid which adds many improvements to the ION blockchain and network including added speed, enhanced security and anonymity.*

*PoS (Proof of Stake = software mining): An action and process of generating rewards by locking coins within a local wallet for Staking or through ION Masternode rewards that help to secure the network gain rewards (income).

*PoW = (Proof of Work = hardware mining): An action block and process of generating rewards by solving blockhashes which are complex mathematical problems, if a miner with their mining hardware solves the particular blockheight with is a totally unique hash to any other on the network, they win the block reward.

ION coin blocks are ever moving along and climbing in number one by one, they are set at an incremental time to progress on to the next block with the previous block being full of network unconfirmed new transactions - once the blockhash is solved by a miner, the transactions within the block and mempool can start the confirmation process and then the next blocks transactions will be pooled and ready for the next miner to submit their hashes and win the block reward.

Now you have read some info and background about PoW and PoS systems and mining you may be wanting to get mining ELEC tokens on the ION blockchain :)

**CPU/GPU Progression**

It is possible and in fact, will be required to mine with a suitable computer graphics card or by using more and more CPUs; as more miners with their mining hardware join the ION network, the network difficulty also rises making it harder to solve the blocks as the blockchain progresses.

**Mining with the computers CPU on the IONCORE QT wallet:**

Download the latest release from https://github.com/ionomy/ion/releases, install and let synced fully which is indicated by a green checkmark, you can also see the progress as the wallet is synchronising.

Once fully synced, open the ‘Debug Window’ from the File menu and type:

`setgenerate true -1`

After pressing return on the keyboard, the wallet will start PoW mining and nothing more is needed than to wait and possibly receive a reward but due to solo mining, this is not guaranteed. 
Any sort of mining is a lottery, if you don’t take part there is no chance of a reward, if you do take part, you are taking part of a race with other miners and their hardware. No guarantee of a reward can be made, it is all about chance and one single hash, whatever the size of your mining machine or an entire mining farm.

**Mining.ionomy.com GPU solo mining: pool software, download and setup**

Download the latest release of ccminer from https://github.com/tpruvot/ccminer/releases or a similar X11 algorithm mining software -  be careful with third-party software as malware exists within some of them than can create all sorts of havoc on your machine including theft of your assets...

When downloaded extract the files into a separate folder.

With ccminer, just change the details in the ccminer.conf text file to match the mining pool address details as well your wallet address (as the user entry), use x as the password

Example: 

![ioncoin.conf](https://ionomy.wiki//images/ef9fa508e36db4de23164b4e23ff9b2e.png)

With this and other mining  software that can be run from the command line, change to your own details using the following as an example, some switches and syntax entry could be different, changing some details will work for your particulars rigs setup:

./ccminer-x64.exe  -a x11 -o stratum+tcp://144.76.97.45:3032 -u qQV1KKrqFUeKnPz1gEFq2yX29Zd5XEp4Q -p x 4 -i 18 --devices 0

![command line mining](https://ionomy.wiki//images/cmd_mining.png)

You can run the above example after changing it from a command console or mining executable after setting the arguments.

**Switches**

![ioncoin.conf](https://ionomy.wiki//images/stratum_connect.png)

-a is the algorithm ION utilises (X11).
-o is the IP address of the mining pool
-i is the intensity, how much power you want to put through the device
--devices is to select different GPUS to run on if you have two they will be 0,1 - for example*

_*if you want to set a static diff to match the network or pool stratum difficulty rate do to your setting:_

`./ccminer-x64.exe  -a x11 -o stratum+tcp://144.76.97.45:3032 -u iqQV1KKrqFUeKnPz1gEFq2yX29Zd5XEp4Q -p x,d=1.0  -i 18 --devices 0`

As you are connecting to the mining pool, copy the values that you are provided into the mining software and run.

Now it is just luck!

****WARNING:****

**Any sort of hardware mining can be expensive with the equipment used as well as risky with hardware failure/price volatility. The system running the commands will have extended periods of constant full use and utilization that DOES shorten the life of components, make sure adequate cooling of the devices ‘mining’ and local electrical safety practices are fully adhered to!!!**


No responsibility will be accepted for loss of any potential funds including hardware failure - anything you do with mining or the situations it may create is entirely your responsibility.

Make sure to check your blockhash every so often against and ION blockchain explorer to make sure you are on the correct and preferred fork. 

Have fun ELEC mining!
