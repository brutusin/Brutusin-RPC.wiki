Besides services, Brutusin-RPC allows the developer to create *Topics*, a programming model based on the [Publish–subscribe pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) that lets the applications define client-side functionality that can be triggered on the certain sever events.

In this framework, Topics are implemented over Websockets.

##Server code
Brutusin-RPC topics offer an additional message filtering capability to the standard publish–subscribe model. A filter parameter can be defined to discriminate among subscribers of a topic, that is, messages are delivered only to those topic subscribers that satisfy the filtering criteria. 

Tipically topics are defined, actions use them to fire events, and subscribed clients Javascript callbacks are executed. Topic (un)subscription is implemented by the buitin Websocket service ``.

###Topic implementation
A Brutusin-RPC topic is an instance of a class extending [`org.brutusin.rpc.websocket.Topic<F,M>`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-api/src/main/java/org/brutusin/rpc/websocket/Topic.java), being `F` the filter class, and `M` the message class.

- `public abstract Set<WritableSession> getSubscribers(F filter)`. This is the only method required to be implemented. Returns the subset of subscribers that satisfy the filtering criteria.
- `public final Set<WritableSession> getSubscribers()` Returns the whole collection of active topic subscribers.
- `protected void onSubscribe/onUnsubscribe(WritableSession session)` These two methods are auxiliary methods that subclasses can implement to be keep track by themselves of the actual subscribers of the topic, and create data structures better suited for a efficient topic filtering than iterating over the whole collection of subscribers.

###Publishing from actions
- `public final void fire(F filter, M message)`

###Topic registration

##Client subscription

##Testing


 