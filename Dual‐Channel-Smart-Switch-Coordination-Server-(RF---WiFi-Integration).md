# 🧭 Project Intent Description

The goal of this project is to unify control and state synchronization for home automation switches that can be operated through both WiFi and RF (radio frequency) channels.

Currently, two independent servers handle these interfaces — one for WiFi devices and another for RF devices. This project aims to make them cooperate seamlessly by introducing a shared communication and coordination layer based on MQTT messaging.

Through a system of topics (for commands, state updates, and control claims), both servers can:

- Share the current state of each switch in real time.
- Ensure only one server controls a switch at a given time ("claiming" mechanism).
- Use heartbeat monitoring to automatically detect inactive controllers and reassign control when needed.
- Prioritize the WiFi controller when both are active, while allowing the RF controller to take over if the WiFi one goes offline.

This ensures consistent, conflict-free operation of smart switches regardless of which communication channel (RF or WiFi) is used, providing a resilient hybrid control system for home automation.

---
```
                    +----------------------+
                    |     User Interface   |
                    | (App, Dashboard, etc)|
                    +----------+-----------+
                               |
                               |  Publishes/Receives
                               |  switch/<name>/state
                               |  switch/<name>/cmd
                               v
                  +----------------------------------+
                  |           MQTT Broker             |
                  |      (e.g., Mosquitto)            |
                  +----------------------------------+
                       ^                ^
                       |                |
    Publishes/         |                |          Publishes/
    Subscribes to:     |                |          Subscribes to:
    - switch/<name>/cmd|                |          - switch/<name>/cmd
    - switch/<name>/state               |          - switch/<name>/state
    - switch/<name>/controlledBy        |          - switch/<name>/controlledBy
                       |                |
                       |                |
 +--------------------------------+    +--------------------------------+
 |          WiFi Server           |    |           RF Server            |
 |  - Controls WiFi switches      |    |   - Controls RF switches       |
 |  - Publishes state updates     |    |   - Publishes state updates    |
 |  - Claims control (priority)   |    |   - Claims control if WiFi     |
 |  - Sends heartbeats            |    |     is offline                 |
 +----------------+---------------+    +---------------+----------------+
                      \                                 /
                       \                               /
                        \                             /
                         \                           /
                          v                         v
                 +----------------------------------------+
                 |            Physical Switches           |
                 | (Controlled via RF or WiFi channels)   |
                 +----------------------------------------+
```

## 🧭 Overview of the design

We'll define **three MQTT topics per switch**:
```
+-------------------+------------------------------+---------------------------+
|     Purpose       |             Topic            |      Example Message      |
|-------------------+------------------------------+---------------------------|
|     Command       | `switch/<name>/cmd`          | `ON`, `OFF`, `TOGGLE`     |
|-------------------+------------------------------+---------------------------|
|      State        | `switch/<name>/state`        | `ON`, `OFF`               |
|-------------------+------------------------------+---------------------------|
| Control ownership | `switch/<name>/controlledBy` | `RF`, `WiFi`, `Unclaimed` |
+-------------------+------------------------------+---------------------------+
```
---

## 🧩 Design goals

1. **Only one server executes commands** (no duplicate ON/OFF actions).

2. **State is shared** across all subscribers.

3. **Control ownership is dynamic** (servers can claim/unclaim switches).

4. **Wi-Fi has priority** if both are alive.

5. **If a controller dies**, control automatically reverts to `Unclaimed`.

---

## 🧠 Core concept: Heartbeats and lease time

Each server sends a *heartbeat* to the broker on a topic: ` server/<name>/heartbeat `

Example:
```
server/rf/heartbeat ONLINE
server/wifi/heartbeat ONLINE
```

Clients (or a lightweight monitor script) can watch these and detect if a heartbeat expires (no update after X seconds).

### Implementation details

- Heartbeat published every **1 seconds** (with retained message).

- Each heartbeat message includes a **timestamp**.

- If no update within **3 seconds**, the controller is considered offline.

---

## ⚙️ Behavior logic

Let's walk through what happens operationally:

### 1. **Startup phase**

Each server subscribes to:
```
switch/+/controlledBy
switch/+/cmd
```
Each server publishes: `server/<type>/heartbeat  <timestamp>`

repeatedly with its timestamp.

---

### 2. **Claiming logic**

Each switch starts as: `switch/<name>/controlledBy Unclaimed`

#### a. RF server sees "Unclaimed"

It checks:

- Is `controlledBy` `Unclaimed`?

- Is Wi-Fi heartbeat stale or absent?

If yes → RF claims control: `switch/<name>/controlledBy RF`

#### b. Wi-Fi server sees "Unclaimed" or "RF"

It checks:

- Is Wi-Fi heartbeat alive (itself)? → yes.

- Is it already RF-controlled but RF heartbeat is stale?  
  → then it overrides: `switch/<name>/controlledBy WiFi`

Wi-Fi always overrides if both are alive.

---

### 3. **Command handling**

When any client (e.g. app, automation, or web UI) publishes: `switch/lamp/cmd TOGGLE`

Only the *currently controlling* server executes it.

That server will:

1. Perform the action.

2. Update:
`switch/lamp/state ON|OFF`

3. Update:
`switch/lamp/cmd EXECUTED`


All UIs subscribed to `switch/+/state` update immediately.

---

### 4. **Controller death detection**

If no heartbeat from a controller after 30s:

- A small monitor script (or even the other controller) checks:

- If the missing controller was `controlledBy` any switch → publish:

 ```
 switch/<name>/controlledBy Unclaimed
 ```

- The active controller will then claim it automatically.

---

## 🧰 Implementation pieces