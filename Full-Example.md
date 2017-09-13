```
contract MarketPriceAPI {
  function ETH(uint _id) constant returns (uint256);
  function USD(uint _id) constant returns (uint256);
  function EUR(uint _id) constant returns (uint256);
  function GBP(uint _id) constant returns (uint256);
  function updatedAt(uint _id) constant returns (uint);
}

contract Example {

    MarketPriceAPI public price;

    function Example() {
        //price = MarketPrice(0x2138FfE292fd0953f7fe2569111246E4DE9ff1DC) // MAINNET ADDRESS
        price = MarketPrice(0x97d63Fe27cA359422C10b25206346B9e24A676Ca) // TESTNET ADDRESS (ROPSTEN)
    }

    // returns $5.00 worth of ETH.
    function fiveBucks() constant returns (uint256) {
        uint256 ethCent = price.USD(0);  // returns $0.01
        return ethCent * 500;            // $0.01 * 500 = $5.00 USD.
    }

    // external function that costs $5.00 USD
    function callThatCosts() external payable {
        require(msg.value == fiveBucks());
    }

}
```