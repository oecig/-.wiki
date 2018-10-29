```
import socketserver

class Server(socketserver.BaseRequestHandler):

    def handle(self):
        pass

my_server = socketserver.TCPserver(('127.0.0.1',8800),Server)
my_server.server_forever()
```