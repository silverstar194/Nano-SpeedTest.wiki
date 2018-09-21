When generating blocks for transactions they each require a PoW (Proof of Work). These are computationally expensive to create and we want to offload that CPU usage from our website backend. There are two main ways we will do so:

### dPoW (Distributed Proof of Work)
dPoW uses a network of GPUs and CPUs who donate their computing power for others to use in notable projects. We have been approved to use the service. You can request PoW as follows:
```
URL: http://178.62.11.37:5000/work
Send a post request with json of
{"hash": <hash>, "key" : <key>}
And you’ll get work back
```

I don't want to post API key publicly so send me an email to get it.

General Information about dPoW:
https://www.reddit.com/r/nanocurrency/comments/94lx28/distributed_nano_pow_subscription_system/
https://www.reddit.com/r/nanocurrency/comments/9eg9cx/distributed_nano_pow_subscription_system_update_1/

### AWS Lambda
As a backup to dPoW we can use AWS Lambda to generate PoW. It takes about ~40 seconds per PoW but will not cost anything as AWS has very generous free Lambda limits.
 