# Architecture

A Homebridge 2 platform plugin that shows Eufy Clean robot vacuums in Apple Home as Matter Robotic Vacuum Cleaners. It drives them through whichever cloud each unit was onboarded to, Eufy's MQTT broker or Tuya's mobile API. Setup and configuration are in [README.md](README.md).

## Topology

```mermaid
flowchart LR
    Home["Apple Home"] <-->|"Matter"| Accessory["MatterVacuum"]
    Platform["EufyCleanPlatform"] -->|"builds one set per vacuum"| Accessory
    Platform -->|"login and device list"| CloudApi["EufyCloudApi"]
    CloudApi -->|"HTTPS"| EufyHttp["Eufy HTTP APIs"]
    Accessory <-->|"commands and state"| Vacuum["EufyVacuum"]
    Vacuum <-->|"raw dps"| Mqtt["EufyMqttClient"]
    Vacuum <-->|"raw dps"| Tuya["TuyaCloudTransport"]
    Mqtt <-->|"mTLS, push"| Broker["Eufy AWS IoT broker"]
    Tuya <-->|"HTTPS, poll"| TuyaCloud["Tuya mobile cloud"]
    Broker <--> Robot["Robot vacuum"]
    TuyaCloud <--> Robot
```

| Part | Job | Lives in |
| --- | --- | --- |
| `EufyCleanPlatform` | Config, discovery and retry, accessory lifecycle, state poll | `src/platform.ts` |
| `MatterVacuum` | `VacuumState` to Matter clusters, and Matter commands to `VacuumController` | `src/accessories/MatterVacuum.ts` |
| `EufyVacuum` | Current state, and commands encoded as protobuf | `src/eufy/EufyVacuum.ts`, `dps.ts`, `codec.ts` |
| `EufyCloudApi` | Login, MQTT certificate, device list, choice of transport | `src/eufy/EufyCloudApi.ts` |
| `EufyMqttClient` | Push transport with its own reconnect loop | `src/eufy/EufyMqttClient.ts` |
| `TuyaCloudTransport` | Polling transport over `TuyaCloudApi` | `src/eufy/TuyaCloudTransport.ts`, `TuyaCloudApi.ts` |

The layers meet only at the interfaces in [src/eufy/types.ts](src/eufy/types.ts), which keeps each one testable without the others. A dps (data point) frame is a map of numbered fields, mostly base64 protobuf. Both transports carry the same ones, so nothing above the transport knows which cloud it is on.

## Main flow

```mermaid
sequenceDiagram
    participant Home as Apple Home
    participant Matter as MatterVacuum
    participant Vacuum as EufyVacuum
    participant Transport
    participant Cloud as Eufy or Tuya cloud

    Home->>Matter: start cleaning
    Matter->>Vacuum: start, cleanRooms or cleanScene
    Vacuum->>Transport: sendDps with ModeCtrlRequest on dp 152
    Transport->>Cloud: publish
    Matter-->>Home: optimistic Running state
    Cloud-->>Transport: dps, pushed over MQTT or polled from Tuya
    Transport-->>Vacuum: onDps
    Vacuum-->>Matter: change event, only if state differs
    Matter-->>Home: reported state, at the next change once it agrees or the window has expired
```

The platform also re-reads the Eufy device list every `pollIntervalSeconds` and applies each entry's dps snapshot, because an idle MQTT vacuum never pushes.

## Boundaries and constraints

- **Transport choice must be right.** A Tuya-connected vacuum ignores MQTT, yet the broker accepts the publish without error. A device in Eufy's `devicerelation` list uses MQTT. One missing from it uses Tuya only if its `connect_type` is 2.
- **One `openudid` per install**, kept in the Homebridge persist directory. Eufy ties the MQTT session to it, so a changing id would compete with the phone app.
- **A failed lookup is not a removed vacuum.** An empty device list never unregisters accessories, and a failed one is retried. This does not cover a partial failure: if one list fails and the other returns some devices, accessories missing from the result are removed.
- **The accessory is Matter only.** Without Matter on the bridge, the platform logs a warning and publishes nothing until Homebridge restarts.
- **`proto/cloud/*.proto` are unmodified upstream copies.** See [AGENTS.md](AGENTS.md) and [NOTICE](NOTICE).
- **Room cleaning by `roomId` is unproven.** The reference client never sends a room list. `sceneId` is the proven path.
- **Only `ErrorCode.error` is a fault.** `ErrorCode.warn` carries routine advisories that must not stop the vacuum in Home.

## Key decisions

| Chosen | Rejected | Why |
| --- | --- | --- |
| Eufy and Tuya cloud control | Local Tuya control with a local key and IP | The L60 family speaks protobuf inside data points, and there is no known way to drive it locally |
| Own lean client in `src/eufy/` | Depending on [eufy-clean](https://github.com/martijnpoppen/eufy-clean) | Avoids its heavy dependencies, `console` logging and untyped state, and gives control of reconnects |
| Protos loaded at runtime by `protobufjs` | Generated static code | Keeps the codec small |
| Own MQTT reconnect loop | `mqtt.js` auto-reconnect | Backoff and re-login on a rejected certificate stay explicit and testable |
| Route on each device's `connect_type` | The product's `tuya_pid` | `tuya_pid` describes the model, not how this unit connects |
| Unlisted non-Tuya devices go to MQTT | Treating them as unreachable | Eufy sometimes omits MQTT devices from `devicerelation` |
| Optimistic state after a command | Waiting for the next report | Apple Home updates immediately |
| Raise Node's per-address connect timeout to 2s for Tuya | The 250ms default | Every attempt could time out on distant or unreachable Tuya addresses. The setting is process-wide |
