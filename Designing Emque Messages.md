Emque can be described by a number of software design buzzwords:
* [Asynchronous Messaging](http://www.eaipatterns.com/Messaging.html)
* Event-driven 
* Emque Consuming services/consumers implement the [Observer pattern](http://en.wikipedia.org/wiki/Observer_pattern)
* Messages are broadcast using the [Publish-subscribe (PubSub) pattern](http://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)
* Uses messages to communicate between publishers/producers ([Emque::Producing](https://github.com/teamsnap/emque-producing)) and consumers ([Emque::Consuming](https://github.com/teamsnap/emque-consuming))

All of this means that Emque messages themselves are in-line with what is defined as an [Event Message](http://www.eaipatterns.com/EventMessage.html) by Hohpe & Woolf.

> When a subject has an event to announce, it will create an event object, wrap it in a message, and send it on a channel. The observer will receive the event message, get the event, and process it. Messaging does not change the event notification, just makes sure that the notification gets to the observer.

With an Event Message, the contents are typically less-important as in other types of messages, just the event itself is sometimes enough for Observers/Subscribers/Consumers to act.

But, practically speaking, including some details of the event is required for consumers to process, and some details, if included in the message, can improve consumer efficiency if it doesn't have to look more information up.

It is important to note that Emque as a message producing/consuming pair of libraries are suitable for asynchronous message queues such as RabbitMQ, but are not intended to be tools for other types of SOA messaging such as synchronous http messages.

## Design Tips
* Keep messages small
* Always include properties that consumers have to know to process the event
* Only include details that most consumers will use
* Ensure messages contain keys that the consumer knows how to handle (i.e. if producing app uses roster_id, but consumer uses member_id, the producer must use member_id as the key in the message)