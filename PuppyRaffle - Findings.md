### [M-#] Looping through the `players` array in `PuppyRaffle::enterRaffle` to check for duplicates is potentially a denial of service (DoS) attack. It can greatly increment the gas cost for future entrants.

**Description:** `PuppyRaffle::enterRaffle` function loops through the `players` array to check duplicate players. However, the longer the `PuppyRaffle::players` array is, the more loops the new player would have to go through to check hence the players entering at the begining will pay dramatically less that those who enter later. Every additional address in thre `players` arry ay i an additional check the loop has to make.

```javascript
 // @audit DoS attack
 @> for (uint256 i = 0; i < players.length - 1; i++) {
            for (uint256 j = i + 1; j < players.length; j++) {
                require(players[i] != players[j], "PuppyRaffle: Duplicate player");
            }
        }

 ```

**Impact:**  The gas cost will greatly increase as more players enter the raffle. This will discourage later players from entering the raffle and causing a rush at the start before costs go too high.

An attacker can make the `PuppyRaffle::players` array so big that no one else can enter, guaranteeing themselves the win.

**Proof of Concept:**

If we have two aets of 50 players enter, the costs will be such that:
- the first 50 players ~ 2148748 gas
- the second 50 players ~ 5093780 gas
 This is a difference of about 2945032 gas which is enormous for later entrants.

 <details>
 <summary>PoC</summary>
 Place the following code into `PuppyRaffleTest.t.sol`.

 ```javascript
  function test_DenialOfService() public {
        vm.txGasPrice(1);
        // Let's add 50 players to the raffle
        uint256 numPlayers = 50;
        address [] memory players = new address[] (numPlayers);
        for (uint256 i = 0; i < numPlayers; i++) {
            // create unique synthetic addresses for many players
            players[i] = address(uint160(i));
        }

        // Gas cost to enter the raffle with first 50 players
        uint256 gasStart = gasleft();
        puppyRaffle.enterRaffle{value: entranceFee * players.length}(players);
        uint256 gasUsed1 = (gasStart - gasleft())*tx.gasprice;
        console.log("Gas used to enter raffle with 50 players:", gasUsed1);


        // Gas cost to enter the raffle with second 50 players

        // Let's add 50 players to the raffle
        address [] memory players2 = new address[] (numPlayers);
        for (uint256 i = 0; i < numPlayers; i++) {
            // create unique synthetic addresses for many players
            players2[i] = address(uint160(i + numPlayers));
        }
        uint256 gasStart2 = gasleft();
        puppyRaffle.enterRaffle{value: entranceFee * players.length}(players2);
        uint256 gasEnd2 =  gasleft();
        uint256 gasUsed2 = (gasStart2-gasEnd2)*tx.gasprice;
        console.log("Gas used to enter raffle with 50 players:", gasUsed2);
        console.log(gasUsed2-gasUsed1,"more gas is used to enter the second 50 players because the contract has to loop through the existing players to check for duplicates.");
        // Assert that gas used for second entry is more than first entry

        assert(gasUsed1 < gasUsed2);
    }
 ```
 </details>

 

**Recommended Mitigation:** 
- Consider allowing duplicates: This will allow the same player to enter more than once incase they want to use a different wallet address each time.
- Using a mapping will be applicable in checking for duplicates in real time rather than linear time. A unique uint256 `raffleId` can be mapped to the player address.

```diff

+ mapping(address -> uint256) public addressToRaffleId;
+ uint256 public raffleId = 0;

.
.
.

function enterRaffle(address[] memory newPlayers) public payable {
require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
    for (uint256 i = 0; i < newPlayers.length; i++) {
        players.push(newPlayers[i]);
+ addressToRaffleId[newPlayers[i]] = raffleId;
]

- // Check for duplicates
+ // Check for duplicates only for the new players
+ for (uint256 i =0; i < newPlayers.length; i++) {
+   require(addressToRaffleId[newPlayers[i]] != raffleId, "Puppyraffle: Duplicate player")
+ }

-   for (uint256 i = 0; i < players.length - 1; i++) {
-       for (uint256 j = i + 1; j < players.length; j++) {
-           require(players[i] != players[j], "PuppyRaffle: Duplicate player");
-       }
-   }
    emit RaffleEnter(newPlayers);
}
.
.
.

function selectWinner() external {
+ raffleId = raffleId + 1
        require(block.timestamp >= raffleStartTime + raffleDuration, "PuppyRaffle: Raffle not over");
```

- Alternatively, you could use [OpenZeppelin's `EnumerableSet` library](https://docs.openzeppelin.com/contracts/5.x/api/utils#EnumerableSet).