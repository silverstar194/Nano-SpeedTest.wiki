Documentation on Nano Transactions and PoW


## Nano Nodes
I learned:
1. Nodes can only run on IPV6 but EC2 normally only runs on IPV4 without being rough to setup. Soo... Using socat you can forward traffic between IPV6 and IPV4 ports....
```
(sudo socat TCP4-LISTEN:7076,fork,su=nobody TCP6:[::1]:7076)&
```
2. Syncing nodes take 2 hours. That's a long time use snapshots to swam up new nodes.