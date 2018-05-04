## Creating your own ERC20 Token on the MOAC blockchain

Before you read this page, you should:

* Understand the following general concepts: blockchain, smart contracts, ERC20 tokens;
* Be able to write a basic Ethereum smart contract in Solidity (see tutorial example);

After you read this page, you will be able to:

* Write your own ERC20 token contract;
* Compile and deploy it on the MOAC blockchain;
* Use the ERC20 token;

### Write the ERC20 token smart contract

The [ERC20 standard](https://theethereum.wiki/w/index.php/ERC20_Token_Standard) is developed by the Ethereum community. 

    contract ERC20Token {
      string  public name;   
      string  public symbol;   
      uint    public decimals;
      uint256 public totalSupply;

      function balanceOf(address _owner) public constant returns (uint256 balance);
      function transfer(address _to, uint256 _value) public returns (bool success);
      function transferFrom(address _from, address _to, uint256 _value) public returns (bool success);
      function approve(address _spender, uint256 _value) public returns (bool success);
      function allowance(address _owner, address _spender) public constant returns (uint256 remaining);
      event Transfer(address indexed _from, address indexed _to, uint256 _value);
      event Approval(address indexed _owner, address indexed _spender, uint256 _value);
    }

User can develop its own ERC20 token. For that, we can either use a ready open source library to help with the task, or write the needed smart contracts directly from scratch. We will show both methods below so you can master your ERC20 token development skills.

