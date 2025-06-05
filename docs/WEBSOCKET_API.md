# Websocket API Documentation

This document describes the data structures and communication flow used by the websocket API.

## General Communication Flow

The websocket API allows real-time communication between clients and the server. All communication is done using JSON objects.

Clients establish a websocket connection with the server. Once the connection is established, clients can send messages to the server, and the server can send messages to clients.

## Core Data Structures

The following interfaces define the core data structures used in websocket communication. These interfaces are defined in `src/tracker.ts`.

### `SocketContext`

Represents a websocket connection.

*   `sendMessage(json: object, peer: SocketContext)`: A method to send a JSON object to a peer.

**Example JSON (sent by client or server):**

```json
{
  "type": "offer",
  "payload": {
    // ... offer details ...
  }
}
```

### `Swarm`

Represents a group of peers sharing the same `infoHash`.

*   `infoHash`: The info hash being shared by the swarm.
*   `completedPeers`: An optional set of peer IDs that have completed downloading.
*   `peers`: An array of `PeerContext` objects representing the peers in the swarm.

**Example JSON (typically managed server-side, part of tracker state):**

```json
{
  "infoHash": "abcdef1234567890abcdef1234567890abcdef12",
  "peers": [
    // ... PeerContext objects ...
  ]
}
```

### `PeerContext`

Represents a peer in a swarm.

*   `peerId`: The unique ID of the peer.
*   `sendMessage(json: object, peer: SocketContext)`: A method to send a JSON object to this specific peer.
*   `socket`: The `SocketContext` associated with this peer.
*   `lastAccessed`: A timestamp indicating when the peer was last accessed.
*   `swarm`: A reference to the `Swarm` object this peer belongs to.

**Example JSON (representing a peer, typically managed server-side):**

```json
{
  "peerId": "peer123",
  "lastAccessed": 1678886400000
}
```

### `Tracker`

Represents the tracker itself. This is a server-side concept.

*   `swarms`: A read-only map of swarms, where the key is the `infoHash` and the value is an object containing the list of peers.
*   `settings`: An object containing the tracker settings.
*   `processMessage(json: object, socket: SocketContext)`: A method to process an incoming JSON message from a client.
*   `disconnectPeersFromSocket(socket: SocketContext)`: A method to disconnect peers associated with a specific socket.
```

## Websocket Server Configuration

The websocket server can be configured using the `UwsTrackerSettings` interface, defined in `src/uws-tracker.ts`.

### `server`

*   `port`: The port number the server should listen on (default: `8000`).
*   `host`: The host address the server should bind to (default: `'0.0.0.0'`).
*   `key_file_name`: Path to the SSL key file (optional, for HTTPS).
*   `cert_file_name`: Path to the SSL certificate file (optional, for HTTPS).

### `websockets`

*   `path`: The URL path for websocket connections (default: `"/*"`).
*   `maxPayloadLength`: The maximum allowed size for a message payload in bytes (default: `64 * 1024`).
*   `idleTimeout`: The time in seconds before an idle connection is closed (default: `240`).
*   `compression`: Compression level (0 for disabled, 1 for shared compressor, 2 for dedicated compressor per connection) (default: `1`).
*   `maxConnections`: The maximum number of concurrent websocket connections (default: `0`, meaning unlimited).

### `access`

*   `allowOrigins`: An array of allowed origin strings. If set, only requests from these origins will be accepted.
*   `denyOrigins`: An array of denied origin strings. Requests from these origins will be rejected.
*   `denyEmptyOrigin`: A boolean indicating whether to deny requests with an empty origin (default: `false`).
```
