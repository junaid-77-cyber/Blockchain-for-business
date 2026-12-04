# EX.NO: 01 – CREATING A PRIVATE BLOCKCHAIN

## AIM

To create a private blockchain using Geth, add nodes, create accounts, transfer Ether, and deploy a smart contract using Remix IDE.

## PROCEDURE

### Part 1: Installing Geth and Creating Directories

1. Visit [Geth Official Website](https://geth.ethereum.org/) and download Geth for Windows.
2. During installation, select both **Geth** and **Development Tools**.
3. Open Command Prompt or PowerShell and verify the installation:

   ```powershell
   geth
   ```

4. Create a directory named `go-ethereum`:

   ```powershell
   mkdir go-ethereum
   cd go-ethereum
   ```

5. Create two directories for the blockchain nodes:

   ```powershell
   mkdir node1
   mkdir node2
   ```

### Part 2: Creating Accounts for Nodes

6. Open the project directory in VS Code:

   ```powershell
   code .
   ```

7. Open the terminal and navigate to Node1:

   ```powershell
   cd node1
   ```

8. Create a new account for Node1:

   ```powershell
   geth --datadir "./data" account new
   ```

9. Save the generated public address and password in `info.txt`.

10. Repeat the same procedure for Node2:

    ```powershell
    cd ..
    cd node2
    geth --datadir "./data" account new
    ```

11. Save the generated Node2 account address and password in `info.txt`.

### Part 3: Creating the Genesis Block

12. Create a file named `privateblock.json` inside the main `go-ethereum` directory.

13. Configure the genesis file using the following settings:

   - Replace the Chain ID with your chosen private network ID.
   - Set the initial signer address using the Node1 account address.
   - Add the Node1 and Node2 addresses to the `extradata` field.
   - Allocate an initial balance of `3000000000000000000` Wei to both accounts.
   - Configure the Clique consensus mechanism with a block period of 5 seconds and an epoch of 30000.

### Part 4: Initializing Both Nodes

14. Navigate to the Node1 directory and initialize the blockchain:

   ```powershell
   geth --datadir "./data" init ../privateblock.json
   ```

15. Open another terminal, navigate to Node2, and execute the same initialization command:

   ```powershell
   geth --datadir "./data" init ../privateblock.json
   ```

### Part 5: Creating and Configuring the Bootnode

16. Create a directory named `bnode` inside the main project directory:

   ```powershell
   mkdir bnode
   cd bnode
   ```

17. Generate the bootnode key:

   ```powershell
   bootnode -genkey boot.key
   ```

18. Start the bootnode:

   ```powershell
   bootnode -nodekey boot.key -verbosity 7 -addr "127.0.0.1:30301"
   ```

19. Copy the generated ENODE address and save it in `info.txt`. This address will be used to connect Node1 and Node2.

### Part 6: Starting Node1 and Node2

20. Create a `password.txt` file inside both the Node1 and Node2 directories. Enter the corresponding account password in each file.

21. Start Node1 using the following command:

   ```powershell
   geth --datadir "./data" --port 30304 --bootnodes "enode://YOUR_BOOTNODE_ENODE" --authrpc.port 8547 --ipcdisable --allow-insecure-unlock --http --http.corsdomain="https://remix.ethereum.org" --http.api web3,eth,debug,personal,net --networkid YOUR_NETWORK_ID --unlock NODE1_ADDRESS --password "./password.txt" --mine --miner.etherbase=NODE1_ADDRESS
   ```

22. Start Node2 in a separate terminal:

   ```powershell
   geth --datadir "./data" --port 30306 --bootnodes "enode://YOUR_BOOTNODE_ENODE" --authrpc.port 8546 --networkid YOUR_NETWORK_ID --unlock NODE2_ADDRESS --password "./password.txt"
   ```

23. Replace the placeholders with the following values:

   - `YOUR_BOOTNODE_ENODE` – Generated bootnode ENODE address.
   - `YOUR_NETWORK_ID` – Chain ID configured in `privateblock.json`.
   - `NODE1_ADDRESS` – Node1 account address.
   - `NODE2_ADDRESS` – Node2 account address.

24. Node1 acts as the mining node, while Node2 joins the private blockchain as a non-mining node.

### Part 7: Connecting Remix IDE

25. Visit [Remix IDE](https://remix.ethereum.org/).

26. Open the **Deploy & Run Transactions** section from the left sidebar.

27. Select **Custom - External HTTP Provider** under the Environment dropdown.

28. Enter the Node1 HTTP RPC URL:

   ```text
   http://127.0.0.1:8545
   ```

29. Confirm the connection to the private blockchain.

### Part 8: Creating and Deploying the Smart Contract

30. Open the File Explorer in Remix IDE.

31. Create a new Solidity file named `New.sol`.

32. Enter the following smart contract code:

   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.19;

   contract New {
       string name;

       function setName(string memory _name) public {
           name = _name;
       }

       function getName() public view returns (string memory) {
           return name;
       }
   }
   ```

33. Save the Solidity file.

34. Compile the smart contract using the **Compile** button.

35. Navigate to the Deploy & Run Transactions section and click **Deploy**.

36. After successful deployment, the contract address and transaction details will be displayed in Remix IDE.

## PROGRAM

### 1. Genesis File – `privateblock.json`

The genesis file defines the initial configuration of the private blockchain.

```json
{
  "config": {
    "chainId": 878787,
    "homesteadBlock": 0,
    "eip150Block": 0,
    "eip155Block": 0,
    "eip158Block": 0,
    "byzantiumBlock": 0,
    "constantinopleBlock": 0,
    "petersburgBlock": 0,
    "istanbulBlock": 0,
    "berlinBlock": 0,
    "clique": {
      "period": 5,
      "epoch": 30000
    }
  },
  "difficulty": "1",
  "gasLimit": "8000000",
  "extradata": "YOUR_VALID_CLIQUE_EXTRADATA",
  "alloc": {
    "1d09cd3F475a657381b223A9c91029865b27E027": {
      "balance": "3000000000000000000"
    },
    "e503980FB9E4D17048b973B0ee01759DcF2d7879": {
      "balance": "3000000000000000000"
    }
  }
}
```

**Note:** Replace `YOUR_VALID_CLIQUE_EXTRADATA` with the complete Clique extraData value containing the signer address or addresses.

### 2. Smart Contract – `New.sol`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract New {
    string name;

    function setName(string memory _name) public {
        name = _name;
    }

    function getName() public view returns (string memory) {
        return name;
    }
}
```

**Description:**

- `setName()` – Stores a string value in the smart contract.
- `getName()` – Returns the stored string value.
- The contract is deployed on the private Ethereum blockchain using Remix IDE.

## OUTPUT

### 1. Deploying the Smart Contract in Remix IDE

<img width="1919" height="1137" alt="Screenshot 2026-12-04 084745" src="https://github.com/user-attachments/assets/d45d22b5-15b7-43b3-b7f3-3309d2c38bda" />

### 2. Contract Creation Output in Command Prompt

<img width="1800" height="1090" alt="Screenshot 2026-12-04 084712" src="https://github.com/user-attachments/assets/75dbcc63-189f-4e66-8e3d-260cdefa082f" />

## RESULT

Thus, a private blockchain was successfully created using Geth. Two nodes were configured with individual accounts and connected through a bootnode. Ether was allocated to the accounts, and a smart contract was successfully created, compiled, and deployed using Remix IDE.
