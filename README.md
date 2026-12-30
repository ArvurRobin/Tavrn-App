# Tavrn-App

Tavrn is a self-hosted, decentralized, open-source chat platform. This repository will hold its apps for desktop, web
and mobile. They are variants of one base app, built with [Avalonia UI](https://avaloniaui.net). The installed apps hold
a person's accounts on several Tavrn Nodes and show the Servers of all of them in one list. The Web-App covers the Node
that delivers it.

**Status:** not started. The [Node](https://github.com/ArvurRobin/Tavrn-Node) and the
[Network Coordinator](https://github.com/ArvurRobin/Tavrn-Network-Coordinator) are built first, so there is nothing to
build here yet.

The folder `core` holds one exact version of the shared code from
[Tavrn-Core](https://github.com/ArvurRobin/Tavrn-Core). To get both, use
`git clone --recurse-submodules https://github.com/ArvurRobin/Tavrn-App.git`.

## Licence

Tavrn is free software under the [AGPL-3.0](LICENSE). Whoever offers a modified version to others, also as a hosted
service, must publish their changes.

An [extra permission for the App Store](LICENSE-EXCEPTION.md) is planned. It is still a draft, and contributions from
others can only be accepted once it is final.

## Security

Please report security holes [privately](SECURITY.md).
