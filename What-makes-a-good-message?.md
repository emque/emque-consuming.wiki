Emque can be described by a number of software design buzzwords:
* [Asynchronous Messaging](http://www.eaipatterns.com/Messaging.html)
* is event-driven 
* implements the Observer pattern
* implements the Publish-subscribe (PubSub) pattern
* uses messages to communicate between publishers/producers (Emque Producing) and consumers (Emque Consuming)

All of this means that the messages themselves are in-line with what is defined as an [Event Message](http://www.eaipatterns.com/EventMessage.html) by Hohpe & Woolf.

> When a subject has an event to announce, it will create an event object, wrap it in a message, and send it on a channel. The observer will receive the event message, get the event, and process it. Messaging does not change the event notification, just makes sure that the notification gets to the observer.