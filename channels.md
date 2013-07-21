Anyone service can subscribe to a channel.

Internal channels:
* chat (sending and receiving messages)
* world (Request world data)
* identity (authentication)

A service can subscribe to a channel like so:
``` Ruby
def initialize
  # tell channel manager that the service wants to receive
  # data from the channel "channel_name" and send that data to self (ServiceClassName instance)
  GameOverseer::ChannelManager.subscribe("channel_name, self)
end

# ChannelManager will call update(data) on ServiceClassName when it receives a message with a channel of "channel_name"
def update(data)
  if data['channel'] == 'channel_name'
    p data
  end
end
```