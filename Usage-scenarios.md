ZKbProxy doesn't come with performance guarantees, especially for very high traffic scenarios. That being said a small number of consuming clients (<10) should sit quite happily behind it when under a normal kill rate.

There is also no built-in traffic protection or authentication.

## Scaling out from the proxy

The proxy will sit happily between RedisQ and your consuming application: just configure consuming applications to use the "live stream" HTTP route described [here](https://github.com/jameson2011/zKbProxy/wiki/Web-app-HTTP-routes). All live stream kill messages are distributed to all clients on a at-most-once basis, and in the order by which they were received from RedisQ. 

This scheme has a possibly useful side-effect: you can configure many clients to consume from the proxy, and they are guaranteed to not get the same message instance. This gives you some options for scaling out your clients for both performance and reliability. 

Say you have N clients, all taking kills directly from zKB. Both are behind the same NAT/router. At present, only one of them may take messages from RedisQ, because RedisQ will return 429s (too many requests) for N-1 clients. RedisQ will see only 1 IP address, with the effect that only one client can effectively consume kills.

If you sit the proxy between RedisQ and your clients you'll not get any 429s. Each client will consume the next-in-sequence kill provided by the proxy. If one of your clients goes down, the others will be able to continue seamlessly. You have, in effect, automatic failover, and have a multiplying factor on your processing power.
 
## Dupe kills

Redisq does not guarantee once-only delivery of kills: the same kill ID may appear twice in your stream. zKbProxy tries to eliminate these: it guarantees once-only killmail message _instances_, but not killmail _ids_. Your consuming application should handle possible duplicate kill IDs.

## Multiple apps

To partition the live streams, just use a distinct session. Each session has its own independent stream, following the same at-most-once delivery scheme, buffer size limits. They are expired after a period of inactivity (i.e. a kill is not relayed; null packages do not count) within a default 180 minutes.

## NOTES:
The proxy tries to effectively mirror RedisQ's protocols, within certain parameters. As such, if RedisQ does not offer a particular feature or protocol, nor will the proxy. 

This isn't an officially supported feature. If you find issues with the proxy, please raise an issue, but please bear in mind that I won't necessarily treat as a priority: zKbProxy is first and foremost a test tool.

All kills are delivered by live streaming at-most-once regardless of error. There are no message transaction semantics: the proxy does not confirm that your application has successfully consumed any particular kill, nor resend on application failure. This means that if a consuming fails mid-way through processing a kill message, that same message will not be redelivered to another client. 
