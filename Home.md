<blockquote class="imgur-embed-pub" lang="en" data-id="a/pYwDBQd" data-context="false" ><a href="//imgur.com/a/pYwDBQd"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
# QueueCast 

QueueCast is a general-purpose WebSocket (WS) server developed in Golang using standard libraries such as `http`, `websocket`, and `gzip`. The server is designed to handle client requests following the publisher/subscriber model. It features event filtering by topics, supports event persistence, and offers additional functionalities to enhance the overall experience.

## Features

- **Publisher/Subscriber Model**: QueueCast enables efficient communication between clients using the publisher/subscriber model, allowing clients to publish and subscribe to various topics.
- **Topic Filtering**: Events are filtered based on topics, ensuring that subscribers receive only the relevant events.
- **Event Persistence**: QueueCast supports event persistence, ensuring that events are not lost and can be retrieved when needed.
- **Standard Libraries**: Built using Golang's standard libraries (`http`, `websocket`, and `gzip`), ensuring performance and reliability.
