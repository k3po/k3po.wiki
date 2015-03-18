# Welcome to the K3PO Wiki!

K3PO is a network driver and language agnostic testing framework.  It is designed to be able to create arbitrary network traffic and behavior, and to certify whether a network endpoint behaves correctly when subject to that behavior.  

The network behavior that the K3PO network driver creates is specified in a K3PO scripting language.  This language is described [here](Scripting Language).  

The K3PO network driver can be directed to start emulating behavior defined in scripts via a [control protocol](Control Protocol).  Test frameworks in various programming languages can then utilize the control protocol to leverage K3PO for their own testing needs.

K3PO also consists of a collection of [specifications](Specifications) that validate correctness for a variety of public protocols, such as HTTP ([RFC 7230-7237](https://tools.ietf.org/html/rfc7230)), WebSocket ([RFC-6455](https://tools.ietf.org/html/rfc6455)), etc.

### Architecture Diagram

![Architecture Diagram](https://docs.google.com/drawings/d/12rdciWhNA3YCXOVjtgtV5Uck2fXmydePEG4GKIvnXIs/pub?w=960&h=720 "Simple diagram to be improved")
