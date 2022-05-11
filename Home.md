Welcome to the node-red-contrib-victron wiki!

See [https://www.victronenergy.com/live/venus-os:large#node-red](https://www.victronenergy.com/live/venus-os:large#node-red) for more information on running Node-RED on Venus OS. 

On the [example-Flows](Example-Flows) page you can find some examples. 

## FAQ

### I get numbers with too many decimals / strange rounding

This is the way the messages are coming over the d-bus. If you want specific rounding, you can do this with a Node-RED function containing: 

```
msg.payload = +(msg.payload.toFixed(1));

return msg;
```
