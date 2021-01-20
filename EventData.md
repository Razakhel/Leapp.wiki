`Leapp::EventData` is a custom structure, holding all information related to a polling event.

As of now, this contains:
- The event type (currently tracking, paused, device lost, errors, etc);
- The detected [hands](https://github.com/Razakhel/Leapp/wiki/Hand).

An EventData is returned after each call of `Leapp::Connection::poll()`.