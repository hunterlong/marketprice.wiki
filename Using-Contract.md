The Market Price Ethereum smart contract will allow your contract to fetch current ETH/USD prices. For example, you have a contract with a function that charges $1.25 per call. You function would look like this:

```
function chargeAmount() constant returns (uint256) {
    uint256 cents = price.USD(0);
    return cents * 125;
}

function PayableFunction() external payable {
  require(msg.value==chargeAmount());
  // do awesome functions here, the user paid $1.25 USD. 
}
```