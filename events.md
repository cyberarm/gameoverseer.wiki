List of events that a service can work with.
(Work in progress)
``` ruby
# called when a player joins
on_join(username)

# called when a player leaves
on_leave(username)

# called when a player moves
on_move(username, x, y, z)

# called when a player sends a chat message
on_message(username, message)
```