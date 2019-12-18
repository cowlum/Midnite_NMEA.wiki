TBU


Issues:
While True doesnt proceed past the .recv listen on the to-list while loop.
May just need to setblocking(0)

https://kite.com/python/docs/socket.socket.setblocking