Welcome to the Proof-of-Stake wiki!

### **Proof-of-Stake Security Model and its Limitations**

**ABSTRACT**

The subject of cryptocurrency has attracted so many people around the globe for the last eight years. Satoshi’s Nakamoto’s, the founder of the cryptocurrency of bitcoin is behind this revolutionary digital money market change. Bitcoin cryptocurrency uses its mining algorithm "Proof of Work" or simply PoW system. But Ethereum cryptocurrency launched in January 2016, adopted a new system called "Proof of Stake," or simply PoS, is used as its mining algorithm.


Proof of stake is a system of agreement for digital currencies which is an alternative to proof of the work used in Bitcoin. The main declared benefits of Proof of stake approaches are the absence of costly computations and thus a lower entry barrier for rewards for block generation. In this paper, we discuss the pros and cons of both consensus mechanisms and illustrate that current proof of stake implementation is vulnerable to attacks that are highly unlikely in Bitcoin and evidence of work approaches in general.

**INTRODUCTION**

**The Future-From PoW to PoS**


Proof-of-Work is a term for the rules which determine who gets the Bitcoin blockchain to update transactions. This simply means that in order to obtain the right to change the next block of transactions, you need to provide evidence of a problem that is difficult to resolve but that the network can easily confirm. Therefore, this provides proof that you have tried to solve it.


Bitcoin mining is a term given to how the Bitcoin ledger, known as the blockchain, updates the new blocks of transactions. To give a miner the right to update the ledger, he will have to provide a response to a specific challenge, also known as a proof. This evidence is hard to produce, but it is very easy to validate. For example, it is proof of a challenge to guess a combination with a lock. It's very hard to produce this as you'll have to guess a lot of different combinations – but it's easy to validate once it's produced. Simply enter the combination and see if the lock will open. Another example could be to solve a Rubik's Cube – again, very difficult to achieve, very easy to validate the correct solution.


In the case of Bitcoin, the challenge is to find a random number (once), that if you add it to your transaction block and hash it (i.e. run some kind of mathematical formula on it), the result will be smaller than the system's target number. 


Calculating this number is impossible, the only way it can be found is through trial and error (i.e. guessing). Thus miners spend the whole day guessing numbers until one of them finds the right number. Once that happens, the miner must present his solution (i.e. his proof) to the network and everyone will agree that the next block of transactions will be his block. This method guarantees that only someone who has dedicated ample computational power (or "work") in calculating the number deserves the right to update the transaction ledger.


There is a lot of criticism about the algorithm of PoW consensus. Mainly, that a lot of computing power and energy are wasted just to create random assumptions. Moreover, since miners are grouped together in Mining Pools, this can create a centralization problem where a particular pool has so much mining power that it can carry out a 51 percent attack (i.e. gain control over the blockchain).


Proof of Work Systems has two major drawbacks[1]. The first is that energy is lost, which is bad for the environment. Extra electricity is used as computers do additional mathematical work. This can add up to an extremely large amount of excess use of energy. In fact, this is one of Bitcoin's most common criticisms. A Dutch researcher named Alex de Vries published an essay[2] in May 2018 estimating that Bitcoin mining consumes approximately 24 Terawatt hours of electricity per year— about the same amount of electricity as Ireland's entire nation.

Security is the second major downside of Proof of Work blockchains. Proof of Work blockchains only provide adequate security if a large network of miners compete for block rewards. If the network is limited, it remains possible for a hacker to obtain a simple majority of the computational power of the network and stage what is known as an attack of 51 %.

Finally, with PoW, you are exponentially more likely to mine the next block by scaling up your mining operation. It provides an unfair advantage to richer miners. Because of this, people have begun to propose alternative consensus structures, such as Proof of Stake, which are less energy consuming.

**PROOF OF STAKE**

Unlike the Proof of work, in which the user validates transactions and creates new blocks by doing a certain amount of computer work, a Proof of Stake system requires the user to demonstrate possession of a certain number of cryptocurrency units.

Based on the wealth of the client, the creator of a new block is chosen pseudo-randomly, sometimes known as 'stake'. Blocks are said to be "forged" or "minted" in the Proof of Stake, not mined. Users validating transactions and creating new blocks are referred to as Forgers.

Digital currency units are generated at the release of the currency in most proof of stake case and their number is set. Therefore, the forgers receive transaction fees as rewards rather than using cryptocurrency units as a reward. In some cases, by inflating the inventory of coins, new currency units can be created, and forgers can be rewarded with new currency units created as bonuses instead of transaction fees.

A forger must first put their own coins at' stake' in order to validate transactions and build blocks. Think of this as their investments in an investment account: if they validate a fraudulent transaction, they forfeit their assets and their right to participate in the future as a forger. Once the forger puts up their stake, they may engage in the process of forging, and as they have staked their own money, they are now technically motivated to verify the right transactions.

This method does not provide a way to handle the initial distribution of coins in the cryptocurrency's founding process, so cryptocurrencies using this model either begin with an ICO and sell their pre-mined coins, or start with the work system proof, and then move to the stake system proof later.

**BLOCK SELECTION METHOD IN PROOF OF STAKE**

There needs to be a way to choose which client will be able to forge the next legitimate block in the blockchain for a proof of stake approach to work effectively. Simply selecting the forger by the size of their account balance would result in a permanent advantage for the wealthy forgers who decide to stake more of their cryptocurrency units. 

Many unique selection methods have been developed to address this problem. The ‘Randomized Block Selection' methods and the 'Coin Age Based Selection' methods are the most popular of these methods.

**1. Randomized block selection** 

A formula that looks for the user with the combination of the lowest hash value and the size of their stake is used to select the next forger in the randomized block selection method. Since the size of the stakes is public, each node can usually predict which user to forge the next block will be selected. Nxt and BlackCoin are two proof of stake cryptocurrencies using the selection method of the randomized frame.

**2. Coin Age Based Selection**

The coin age based system chooses the next forger based on the coin age the next forger has put. Coin age is calculated by multiplying the number of days the coins are held as stake by the number of coins staked. Coins must have been held for at least 30 days before being good enough to compete for a block. Users staking older and larger coin sets are more likely to be assigned to forge the next block. Once a user forges a block, they reset their coin age to zero and then have to wait at least 30 days before signing another block. This system promotes a healthy forging environment that is decentralized. Peercoin is a cryptocurrency based on a proof-of-stake system that uses the selection process of coin age combined with the approach of randomized selection method. Developers of Peercoin say that this makes it harder for a malicious attack on the network, as buying more than half of the coins is probably more expensive than purchasing 51 % of the proof-of-work hashing power.

**COMPARISONS BETWEEN PROOF OF STAKE AND PROOF OF WORK**

Although this debate has numerous facets, in my opinion, it all boils down to two things: security and economics. Nonetheless, both agreed to reach consensus conceptually, they vary in approach, i.e. the strategy adopted by each.
Will PoW, while maintaining costs, be considered scalable in terms of mining & reliability (i.e. security)? What's the same with PoS? Naturally growing needs more capital and therefore more costs to develop tools like security? How appealing is one device as opposed to the other? Below Table describes the functionality of PoW and PoS[3].

It'Bitcoin makes collecting a majority of the hashing power very costly. It provides a level of security: There will be no chance for a single hacker to collect the mining power needed to disrupt the Bitcoin network. But disadvantages also exist. The first is economic: most of the value of freshly mined Bitcoins flows into buying hardware and energy from the ecosystem. 

We are paying for this with Bitcoin's inflation, and attributing much of this year's price decline to the inflation rate is not farfetched. However, due to unforeseen situations such as wars, natural disasters, political conflicts, etc., the inflation rate may not be lowered at times. But this only raises another question: will a decreasing reward for mining provide proper security? The second problem is that mining adds uncontrollable risk factors because they are not Bitcoin's own parameters. Just imagine that one supplier will produce ASICS (Application Specific Integrated Circuits) at one-tenth the price of its rivals due to some technological breakthrough. PoS aims at addressing these issues and enhancing Bitcoin by using the coins themselves as the scarce resource to reach consensus, rather than hashing energy. 

With PoW, an attacker must either buy lots of hashing energy, or at least get leverage over it; by bribing mining pool operators, for example. PoS's development eliminated some of Bitcoin's 51 percent presumption of system security issues. That is, the system is considered stable when the network mining power is taken over by a minimum of 51 % and above of good nodes. When this is done, the cost of managing a significant stake may be higher than the cost of gaining significant mining resources, resulting in a much higher cost of attacking the process. In addition, the coin age of the attacker is consumed during the attack, which can make it harder for the attacker to continue to prevent transactions from manipulating mining capacity. So any attack attempt will significantly drive up the price and make it prohibitive. Imagine what would happen to the price of Bitcoin if someone were trying to purchase 7 million coins. PoS also has an economic benefit. 

To order to prevent financial dilution, transaction fees and a potential block bonus can be charged to the coin holders. Some cash has to flow out of the economy to buy security-providing external resources that could be perfect for the currency's value. Table 1 below compares the core features of the PoW and PoS systems.

# **PoW**                    
**Mine** The probability of mining block depends on how much work is done by the miner
	
**51% Attack** Less incentive to avoid 51% attack

**Energy** High consuming
	
**Centralized vs Decentralized**  Have very powerful mining communities which tends to become centralized over time    

**Block target time** Generate every 10

# **PoS**
**Mine** Person can mine depends on how many coins he/she holds
	
**51% Attack** 51% attack is more expensive

**Energy** Less consuming
	
**Centralized vs Decentralized**  Need to grow its mining communities to keep the decentralized network    

**Block target time** Generate every 15 Sec


**ATTACK VECTORS FOR PROOF OF STAKE** 

For Stake Proof, there are possible attack vectors, few important are explained below[4].

**1. Long Range Attack**
A long-range attack is a situation in which an attacker builds a branch on the blockchain beginning from the block of Genesis and overtaking the main chain. A notion called Weak Subjectivity is the main reason why there are Long Range attacks. This term Weak Subjectivity is used to describe an issue that affects new blockchain network nodes and nodes that are bought online after being offline for a significant amount of time. Poor subjectivity does not impact online nodes.
        When adding a new node to the network, the genesis block will always be provided. This is the only block recognised as the first by all nodes. The node will be introduced along with the genesis block with all of the blockchain's currently released branches. Unfortunately, the node will not be able to tell at once which branch is the main chain.

**2. Nothing at Stake Attack**
One problem that may occur with PoS networks is the "nothing-at-stake" issue [5], where block generators / validators have nothing to lose by voting for multiple blockchain tales, thereby preventing consensus from being reached. Because there is no expense to operate on several chains, unlike in PoW systems.
A hypothetical security hole in proof-of-stake schemes is the issue of nothing-at-stake. The problem will arise whenever the blockchain has a fork, either due to a malicious action or inadvertently when two honest validators simultaneously propose blocks.


It is in the best self-interest of all miners to start mining all chains whenever a fork occurs. For this, there are two reasons:
* Mining costs don't exist, so the mining of both chains doesn't affect the bottom line of a producer.
* When miners keep mining only one fork and one of the other forks gets longer, the miners won't benefit from any of the time they've spent mining the shorter chain. In other words, mining all the forks means that no matter which fork wins, the miner gets their reward.


There are several ways that an exploit of a security issue that nothing-at-stake might fail.
* Some miners may know that a fork is malicious and have chosen not to mine it to maintain the network's integrity.
* Some miners can act unethically and mine only 1 chain at a time, even if it is less profitable.
* Generic mining technology won't be able to mine all forks, so miners would need to adjust their validation code to do so.


**3. 51% Attack**
You may think that such an attack requires a maximum of 51% of the network cost, but in some PoS network it is estimated that the amount of stake needed to carry out such an attack is as small as 33%. And the attacker doesn't even need the stake himself with delegations or votes, but is fine with the support of the third party network, which he can gain by buying votes or bribery. It is important to note that 1⁄3 of the total supply is not provided by the attacker, but rather 1⁄3 of the effective stake, which could be significantly lower. In the case of 51 % attack, the recovery process is slightly different for PoS and PoW algorithms [6]. A PoW blockchain would roll back to a point before the attack, reversing those transactions, "not counting" the attack, but that doesn't stop the attacker from buying the hash power again and restarting the attack. They don't even need to spend more money if they own the energy or have a botnet, they can recycle the existing resources. It does not take off the attacker's resources. In PoS, after a rollback, it is possible to blacklist the address of the attacker and simply' delete' those coins. This would increase the value of the remaining coins in the process and would allow the attacker to repurchase the coins in an effort to relaunch the attack. This is particularly risky for them if they cut the coins because they no longer have access to them and they have to pay the lender back.


**Limitations of Proof of Stake**

The one clear disadvantage is that if you start a PoS chain without first investing significant non-refundable costs, such as mining, the network will be controlled by the rich who can pre-purchase tokens. This is the issue with new PoS networks-all starting with pre-sales. This is also why only Ethereum can succeed, as it has spent five years of mining in the initial creation of ether tokens, and these tokens can be used as the basis in the PoS chain. 

The rich who purchased ether in 2015, when it was cheap, have long since recycled it back into the network, and the miners have gained their share, or distributed ether to the wider public as well. Consequently, we have an inherent value that decentralizes total supply control. There are two main problems that need to be considered when using the Proof of Stake[9]. 

**1. The Monopoly Problem**

When it comes to the Proof-of-Stake, its critical point of weakness is also what is considered its primary merit. Essentially, the question of monopoly exists in any environment in which the main stakeholder retains complete control and influence in both the technical and economic aspects of the system. Usually, the main stakeholder will implement changes in a proof-of-stake process without taking the opinions of the group, companies, miners, and developers. This dimension runs counter to the goal of creating a decentralized ledger-based cryptocurrency as voting power is centralized.

**2. The Bribe attack**

A malicious agent in this case makes an investment operation designed to reverse it later. Once the transaction is authenticated, the attacker starts building a replacement chain secretly based on the block that precedes the one that houses the transaction. It is accepted as the new authentic chain after the transaction of the attacker receives the required proportion of confirmation and is longer than the legitimate chain. This factor leads to the payment being reversed.

**CONCLUSION**

As mentioned by the Bitfury Group[7], there are several digital currencies currently implementing some form of  proof of stake, including Peercoin, Nxt, Novacoin, BlackCoin, and BitShares. Pure proof of stakeholder approaches, however, pose significant security threats that can not be recreated in proof of work systems  (including Bitcoin).
Such problems are inherent in proof of stake algorithms, as proof of stake agreement is not rooted in the physical world (cf. proof of work with hashing equipment).

That's why virtually all currencies that rely on proof of stake use additional mechanisms to address security issues. For example, by using a time-constrained version of proof of work, the initial distribution problem can be solved; double-spending attacks can be avoided by including data about recent blocks into transactions. Such changes, however, can be regarded as ad-hoc and incomplete. Unlike proof of work, there is no objective of Proof of stake consensus; new users can not accurately determine the state of a PoS system based solely on protocol rules and a list of blocks and other network messages from peers. A proof of stake model needs to implement low subjectivity by mixing protocol rules with social-driven security in order to avoid the blockchain's long-range forks.The social component of PoS systems weakens their mathematical soundness and decentralization.

Proof-of-Stake schemes, as Vitalik Buterin puts it[8], are essentially permanent nobilities where the participants of the genesis block allocation always have the ultimate say. Regardless of what happens ten million blocks down the road, members of the genesis block can always come together to launch an alternative fork with an alternative transaction history and take over that fork.

Delegated structures are a recent development in the proof of stake. While these systems solve several major problems with the straightforward implementation of PoS, they are not yet widespread, making evaluating their security difficult. Nonetheless, delegated PoS solves the problem of "nothing at stake" and avoids device short-range attacks.

**WORKS CITED**


[1] Proof of Work: A Detailed Overview of PoW Systems *Daniel - December 5, 2018*
URL:https://komodoplatform.com/proof-of-work/#:~:targetText=There%20are%20two%20primary%20disadvantages,amount%20of%20excess%20electricity%20consumption.


[2] Christopher Bendiksen*, Samuel Gibbons* and Eugene Lim** *CoinShares Research & **Three Body Capital - The Bitcoin Mining Network. 
URL: https://coinsharesgroup.com/assets/resources/Research/bitcoin-mining-network-november-2018.pdf


[3] Comparison Between PoW and PoS Systems Of Cryptocurrency *Mohammad A. AlAhmad, Abdullah Al-Saleh, Fahad A. AlMasoud*
URL: https://pdfs.semanticscholar.org/d827/273c5a52416c5ed62d81ba8e0e573269563f.pdf


[4] Research Report: Is Proof of Stake better than Proof of Work?
URL:https://blog.stakingrewards.com/research-report-breaking-down-differences-between-pow-and-pos/


[5] Nothing-at-stake problem
URL: https://golden.com/wiki/Nothing-at-stake_problem


[6] How Proof of Stake Renders a 51% Attack Unlikely and Unappealing
URL:https://blog.qtum.org/how-proof-of-stake-renders-a-51-attack-unlikely-and-unappealing-ddebdc91a569


[7] Disadvantages of the Proof-of-Stake Framework
URL: https://www.quora.com/What-are-the-disadvantages-of-proof-of-stake-blockchain-technology


[8] Vitalik Buterin (2014). On stake. In: Ethereum Blog 
URL: https://blog.ethereum.org/2014/07/05/stake/


[9] Proof of Stake versus Proof of Work * White Paper * BitFury Group * Sep 13, 2015 (Version 1.0)
URL: https://bitfury.com/content/downloads/pos-vs-pow-1.0.2.pdf
