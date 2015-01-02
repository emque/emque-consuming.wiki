Emque can be described by a number of software design buzzwords:
* [Asynchronous Messaging](http://www.eaipatterns.com/Messaging.html)
* is event-driven 
* Emque Consuming services/consumers implement the Observer pattern
* messages are broadcast using the Publish-subscribe (PubSub) pattern
* uses messages to communicate between publishers/producers ([Emque::Producing](https://github.com/teamsnap/emque-producing)) and consumers ([Emque::Consuming](https://github.com/teamsnap/emque-consuming))

All of this means that the messages themselves are in-line with what is defined as an [Event Message](http://www.eaipatterns.com/EventMessage.html) by Hohpe & Woolf.

> When a subject has an event to announce, it will create an event object, wrap it in a message, and send it on a channel. The observer will receive the event message, get the event, and process it. Messaging does not change the event notification, just makes sure that the notification gets to the observer.

With an Event Message, the contents are typically less-important as in other types of messages, just the event itself is sometimes enough for Observers/Subscribers/Consumers to act.

But, practically speaking, including some details of the event is required for consumers to process, and some details, if included in the message, can improve consumer efficiency if it doesn't have to look more information up.

## Design Tips
* Keep messages small
* Always include properties that consumers have to know to process the event
* Only include details that most consumers will use