# Welcome to the K3PO Wiki!

K3PO is a network driver and language agnostic testing framework.  It is designed to be able to create arbitrary network traffic and behavior, and to certify whether a network endpoint behaves correctly when subject to that behavior.  

The network behavior that the K3PO network driver creates is specified in a K3PO scripting language.  This language is described [here](Scripting Language).  

The K3PO network driver can be directed to start emulating behavior defined in scripts via a [control protocol](Control Protocol).  Test frameworks in various programming languages can then utilize the control protocol to leverage K3PO for their own testing needs.

K3PO also consists of a collection of [specifications](Specifications) that validate protocol for a variety of public protocols, such as HTTP(RFC 7230-7237), WebSocket (RFC-6455), etc.

# Table of contents

- K3PO Scripting
  - [Basic Scripting Language](Scripting Language)
  - [Scripting with HTTP](Scripting with HTTP)
  - [Sample K3PO Scripts](Sample K3PO Scripts)
- Test Frameworks
  - [JUnit Test Framework](JUnit Test Framework)
- [Specifications](Specifications)
- [Architecture](Architecture)
- [Control Protocol](Control Protocol)
- [FAQ](Faq)
