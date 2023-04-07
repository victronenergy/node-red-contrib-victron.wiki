Welcome to the node-red-contrib-victron wiki!

See [https://www.victronenergy.com/live/venus-os:large#node-red](https://www.victronenergy.com/live/venus-os:large#node-red) for more information on running Node-RED on Venus OS. 

- More information on the [available nodes](Available-nodes)
- Also check out some [example flows](Example-Flows)

In November 2022 we hosted a webinar, which is archived on YouTube.
- [Part 1/3: Getting Started](https://www.youtube.com/watch?v=i_iaciqn_Fg)
- [Part 2/3: Basic building blocks and the Dashboard](https://www.youtube.com/watch?v=_J2rVNLrDIg)
- [Part 3/3: Complex flows and dashboard example](https://www.youtube.com/watch?v=8ceMtBo3orM)

## FAQ

### I get numbers with too many decimals / strange rounding

This is the way the messages are coming over the d-bus. If you want specific rounding, you can do this with a Node-RED function containing: 

```
msg.payload = +(msg.payload.toFixed(1));

return msg;
```
