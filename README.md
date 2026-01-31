# LoRaWeave

I want to create a mesh network from scratch with **LoRa radio**, **custom PCBs** and **firmware**. I want 3-5 nodes that can talk to each other with LoRa radio, each one able to send messages, receive messages and relay messages to/from other nodes.

I know that there are projects like **Meshtastic** , **MeshCore** and **Heltec** that already exist and do this, however, they're enormous and complex. I intend on **writing my own firmware** so I actually know what's going on instead of just using someone else's code.

How it works: Once a message is sent from one node, that message can be relayed by different nodes until it reaches where it needs to go. I'll have LEDs blink for sending and receiving messages. I'll also test what happens if I cut off one of the middle nodes, the mesh network will either try to find a new route (it should) or fail (which it shouldn't but either way, I'll learn something).

Why am I doing this: Mesh networking sounds cool, however, I didn't understand exactly how mesh networking worked. It was one thing to read about routing and the problems with certain nodes failing, but when it happens in front of you with hardware, it's another. I want to see how it works when the network tries to reroute around failure.

I plan on keeping it all very minimal. Nothing really stellar in terms of routing, no screens, etc. just getting messages from Point A to Point B. I feel that I would learn more about small problems done well than getting overwhelmed by grandiose problems that end up being done poorly due to getting bogged down. If it all works, it would be awesome to have custom PCBs proving the point of mesh networking with straightforward firmware that I could explain every line of code for.


## License

[MIT](https://choosealicense.com/licenses/mit/)
