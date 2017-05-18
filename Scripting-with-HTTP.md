Before reading this you may want to become familiar with the [generic K3PO scripting language](Scripting-Language)

Also, feel free to skip to the [script examples](Sample K3PO Scripts)

## Changes
This document reflects syntax supported by the latest k3po release. Important differences compared to prior versions are as follows:
- prior to k3po release 3.0.0-alpha-66 accept and connect URIs were not quoted
- prior to k3po release 3.0.0-alpha-66 transport, read and write options did not have the `http:` prefix (for example, the syntax for `read http:method “get”` was `read method “get”`

## Accepts and Connects

To script in http simply change the scheme on the `accept` and `connect`
```
accept "http://somehost:8000/path"
accepted
connected
```

or

```
connect "http://somehost:8000/path"
connected
```

## Sample script

Its easier to dive right in so here is a sample script that switches to websocket

```
accept "http://somehost:8000/path"
accepted

# processing the request
read http:method “get”
read http:parameter “.kl” “y”
read http:header “Upgrade” “websocket”
read http:header “X-Must-Be-Absent” missing

# processing the response
write http:status “101” “Switching Protocols”
write http:header “Upgrade” “websocket”

# implicitly tcp, only for when there is a 101
read [0x82 ….
close 
closed
```

## Reference

### Transport

Both connect and accept support a transport option to connect or accept on a physical host or port different from the logical one contained in the HTTP request:
```
accept "http://localhost:8080/index.html"
       option http:transport "tcp://localhost:8081"
```
```
connect "http://localhost:8080/index.html"
        option http:transport "tcp://localhost:8081"
```

### Request Ordering

You must use barriers plus "connect await" to guarantee the ordering of HTTP requests, otherwise they may be executed in any order:

```
connect "http://localhost:8000/resource"
connected

write ...
read ...
read notify FIRST_DONE

connect await FIRST_DONE
connect "http://localhost:8000/resource"
connected
```
### Headers

The existence and value of a http header can be validated as follows:

`read http:header “Literal Text” <message>`

where message is any standard text based message type (regex, literal text, etc). When a regex is used, it should not include the comma (',') character, since k3po currently assumes all header values can be in the form of a comma-separated list.

writing a header is simply

`write http:header "Literal Text" <message>`

Read headers may have more than one read per header name but may match multiple values.  For example

`read http:header “Color” “red” “blue” `

will match http headers formatted as 
`color: red, blue`

```
color: red
color: blue
```

or 
```
color: red
color: red, blue
```

but not
```
color: blue
color: red
```

nor
`color: blue, red`

because ordering of HTTP headers changes the meaning.

### content-length header

In most cases you will not want to manually calculate the size of the content length.  Therefore, content-length is a special header.  Adding it will automatically calculate the content length of the request.  No value is required, for example:

`write http:header content-length`

### Methods 

Methods take one message

`read http:method <message>`

`write http:method <message>`


### Parameters
Read parameters are like headers

`read http:parameter “.kl” “y”`

write parameters can be added to the url on the connect

`connect "http://localhost:8000?param=value`"

### Version

By default all versions are HTTP/1.1.  But it can be read or written like methods

`read version <message>`

`write version <message>`


### Status

`read http:status <message> <message>`
`write http:status <message> <message>`

### Read and Write close

In order to inform the K3PO driver that no more headers are expected and that it is alright to flush the request to the wire, a `read close` or `write close` is expected after the request or response.

### Content via content-length, Connection: close, Chunking, and WebSocket 

Data can be written after the request headers via `read` and `write` keywords.  The K3PO driver will automatically parse the headers and determine how to send the content be it as http content, http chunks, or raw data as per WebSocket or Connection: close.  The `read close` or `write close` will signal the end of the data. 

### Options

Sometimes the channel must manipulate the data coming in and out.  For example, when using WebSocket the data must often be masked.  You can specify the read or write to apply and option to the read or writes as follows

`read http:option <option-type> <message>`

`write http:option <option-type> <message>`

As of now, the only supported option-type is `mask`, which takes literal bytes and masks the output with it.  For example

```
read http:option mask ${readMask}
read [0..125]
read http:option mask [0x00 0x00 0x00 0x00]
```

where read mask is a 4 byte value.

