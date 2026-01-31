# LoRaWeave
<img width="1200" height="968" alt="Document1" src="https://github.com/user-attachments/assets/7e376f48-9d0d-4cae-8d25-1d91e2a9f9ad" />

## What is this project?

LoRaWeave is a small mesh network built from scratch using LoRa radio, custom PCBs, and custom firmware. The project consists of 3–5 identical nodes that can send, receive, and relay messages between each other over LoRa.

While projects like Meshtastic, MeshCore, and Heltec already exist, they are large and complex. For this project, I’m writing my own simplified firmware so I can clearly understand how the network works instead of relying on existing code.

## Why I made this project

I made this project because mesh networking sounded interesting, but I didn’t fully understand how it worked in practice. Reading about routing and node failures was one thing, but seeing it happen on real hardware is very different.

By building a physical LoRa mesh, I want to understand how messages move through a network and what happens when a node in the middle goes offline and the network needs to reroute or fails.

## How it works / How to use it

Each node runs the same firmware and can act as both a sender and a relay. When a message is sent from one node, nearby nodes forward it until it reaches its destination.

The network can be tested by powering nodes on and off to observe how message delivery changes when intermediate nodes are removed. The firmware is intentionally minimal, focusing only on getting messages from Point A to Point B.

## Design philosophy

This project is intentionally kept small and simple. I avoided complex routing algorithms, screens, or extra features so I could focus on understanding the core ideas behind mesh networking.

My goal is to build something small but done well, with hardware and firmware that I fully understand and can explain line by line.

## License

[MIT](https://choosealicense.com/licenses/mit/)
