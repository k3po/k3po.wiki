## TCP

A simple TCP client, which connects to the specified URL, then disconnects immediately:

```
  # tcp.client.connect-then-close
  connect tcp://localhost:9876
  connected
  close
  closed
```

And the corresponding simple TCP server, which listens on the specified URL, accepts a connection and then closes that connection immediately:

```
  # tcp.server.accept-then-close
  accept tcp://localhost:9876
  accepted
  connected
  closed
```

Slightly more complex examples demonstrating sending and receiving of the obligatory “Hello, World!” string, as if we were writing an echo client and server:

```
  # tcp.client.connect-then-close
  connect tcp://localhost:9876
  connected
  write “Hello, World”
  read “Hello, World”
  close
  closed
```

and the server equivalent:

```
  # tcp.server.accept-then-close
  accept tcp://localhost:9876
  accepted
  connected
  read “Hello, World!”
  write “Hello, World!”
  closed
```

You can use pattern messages to properly echo back whatever is read in.  For example, the following would define a server which reads everything (up to a newline character) sent by a client, then echoes those bytes (including a newline) back to the client:

```  
  accept tcp://localhost:9876
  accepted
  connected
  read /(<?greeting>.*)/
  write ${greeting}
  write “\n”
  close
  closed
```

What if you want to write a server which waits for the client to close the channel first?

```
  accept tcp://localhost:9876
  accepted
  connected
  read “Hello”
  write “Goodbye”
  closed
```

Reading a sequence of bytes:
```
   connect tcp://localhost:9876
   connected
   read [0x48 0x65 0x6c 0x6c 0x6f 0x2c 0x20 0x57 0x6f 0x72 0x6c 0x64 0x21 0xa]
   close  
   closed
```

Reading a fixed number of bytes where you don’t care about the value: 

```
  connect tcp://localhost:9876
  connected
  read  [0..6]
  close
  closed
```
Reading a variable number of bytes:

```
  connect tcp://localhost:9876
  connected
  read short (:numRead)
  read  [0..${numRead}]
  close
  closed
```

EL functions

```
  connect tcp://localhost:9876
  connected
  read ${currentDateTime()}
  close
  closed
```

## HTTP
Simple Http Client Connect
```
connect http://localhost:8000/
connected
write method "get"
write header "some" "header" 
write close
read header "some" "header"
read closed
```

Http server receiving GET request and giving response having content taken from headers:
```
accept http://localhost:8000/
accepted
connected
read method "GET"

# exact text
read header "some" "header3" "header2" 
read header "some" "header" "header5" "header4"

# regex
read header "some" /Hello.+/ /(?<Capture>Howdy.+)/
read header "some" /(?<Length>\d+)/

read closed
write header "some" "header" "header2" "header3"
write header content-length
write ${Length}
write ${Capture}
write close
```

Websocket Server
```
accept http://localhost:8001/echo
accepted
connected
read method "GET"
read header "Upgrade" "websocket" 
read header "Connection" "Upgrade" 
read header "Host" "localhost:8001" 
read header "Origin" "http://localhost:8001" 
read header "Sec-WebSocket-Key" "uoH83mU2xzVTb+Gw6YWVJg==" 
read header "Sec-WebSocket-Version" "13" 

write status "101" "WebSocket Protocol Handshake"
write header "Connection" "Upgrade"
write header "Date" "Tue, 15 Apr 2014 01:13:18 GMT"
write header "Sec-WebSocket-Accept" "TXCKJSpylVJ7v9ZGLGbt58vypzE="
write header "Server" "Kaazing Gateway"
write header "Upgrade" "websocket"

# Response WS Connection Close
write [0x88 0x02 0x03 0xE8]

# Request WS Connection Close
read [0x88 0x02 0x03 0xE8] 

close
closed
```

Http Client Post with Chunking
```
connect http://localhost:8000/
connected

write method "POST"
write header host
write header "Date" "Fri, 31 Dec 1999 23:59:59 GMT"
write header "Content-Type" "text/plain"
write header "Transfer-Encoding" "chunked"
write "Chunk A"
write "Chunk B"
write "Chunk C"
write close

read status "200" "OK"
read header "Content-Length" "7"
read "content"
read closed

```

Http Connection Close
```
accept http://localhost:8000/
accepted
connected

read method "POST"
read header "Date" "Fri, 31 Dec 1999 23:59:59 GMT"
read header "Content-Type" "text/plain"
read header "Content-Length" "11"
read "Hello World"
read closed

write status "200" "OK"
write header "Date" "Fri, 31 Dec 1999 23:59:59 GMT"
write header "Content-Type" "text/plain"
write header "Connection" "close"
write "Content A"
write "Content B"
write "Content C"
write close
```

Websocket Mask
```
property key ${ws:handshakeKey()}
property writeMask ${ws:randomBytes(4)}

connect http://localhost:8080/echo
connected

write method "GET"
write version "HTTP/1.1"
write header host
write header "Upgrade" "websocket"
write header "Connection" "Upgrade"
write header "Sec-WebSocket-Key" ${key}
write header "Sec-WebSocket-Version" "13"

read status "101" /.+/
read version "HTTP/1.1"
read header "Upgrade" /(?i:websocket)/
read header "Connection" /(?i:Upgrade)/
read header "Sec-WebSocket-Accept" ${ws:handshakeHash(key)}

read [0x81 0xfd] ([0..4] :readMask)
read option mask ${readMask}
read [0..125]
read option mask [0x00 0x00 0x00 0x00]

write [0x88 0x82]
write ${writeMask}
write option mask ${writeMask}
write [0x03 0xea]
write option mask [0x00 0x00 0x00 0x00]

```
## connect and accept transport option
```
accept http://localhost:8080/index.html
       option transport tcp://localhost:8081
accepted
connected

read method "GET"
read header "Host" "localhost:8080"
read closed

write status "200" "OK"
write header "Content-Type" "text/html"
write header content-length
write "<html><body>Hello World!</body></html>"
write close

# Delay connect, direct logical port 8080 to physical 8081
connect http://localhost:8080/index.html
        option transport tcp://localhost:8081
connected

write method "GET"
write header host
write close

read status "200" /.+/
read header  "Content-Type" "text/html"
read header "Content-Length" /.+/
read "<html><body>Hello World!</body></html>"
read closed
```
## connect await
This is particularly useful for ordering HTTP requests, since otherwise there is no guarantee in which order they will be executed.
```
connect http://localhost:8000/resource
connected

write method "GET"
write header "Authorization" ${invalidAuthHeader}
write flush

read status "401" "Unauthorized"
read header "WWW-Authenticate" /Basic realm=.+/
read notify FIRST_DONE

connect await FIRST_DONE
connect http://localhost:8000/resource
connected

write method "GET"
write version "HTTP/1.1"
write flush

read status "407" "Proxy Authentication Required"
read header "Proxy-Authentication" /Basic realm=.+/
read notify SECOND_DONE

connect await SECOND_DONE
connect http://localhost:8000/resource
connected

write method "GET"
write header "Proxy-Authorization" ${authHeader}
write flush

read status "200" "OK"
```