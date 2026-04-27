## What is MQTT?
MQTT (Message Queuing Telemetry Transport) is a lightweight messaging protocol ideal for IoT and real-time applications. EDCoPTER can publish status and telemetry data to an MQTT broker, allowing you to integrate with home automation, dashboards, or other tools.

---

## Features
EDCoPTER's MQTT integration provides:
- **Status Publishing**: Sends EDCoPilot connection status (connected/disconnected) to MQTT.
- **Control Board States**: Publishes control board (button) states.
- **Location Updates**: Publishes current location (system, station, body, etc.).
- **Ship Status**: Publishes ship status data.
- **Custom Messages**: Allows publishing custom data to any topic under the base topic.
- **Deduplication**: Prevents duplicate status messages within a short window.

---

## Configuration
1. **Enable MQTT**
   - Edit your EDCoPTER configuration file (usually `config.json` in your user data directory).
   - Set `mqtt.enabled` to `true`.
2. **Set Broker URL**
   - In `config.json`, set `mqtt.brokerUrl` to your MQTT broker address (e.g., `mqtt://localhost:1883`).
3. **Base Topic**
   - The default base topic is `edcopter`. All published topics are prefixed with this (e.g., `edcopter/edcopilot_status`).
4. **Restart EDCoPTER**
   - After saving changes, restart EDCoPTER for the new settings to take effect.

---

## How It Works
- When enabled and connected, EDCoPTER will automatically publish:
  - **EDCoPilot Status**: Connection state changes (topic: `edcopter/edcopilot_status`).
  - **Control Board**: Button states (topic: `edcopter/control_board`).
  - **Location**: System, station, and body info (topic: `edcopter/location`).
  - **Ship Status**: Ship telemetry (topic: `edcopter/ship_status`).
- All messages include a timestamp.
- You can also publish custom messages via integrations or scripts.

---

## Example config.json (snippet)
```json
"mqtt": {
  "enabled": true,
  "brokerUrl": "mqtt://localhost:1883",
  "baseTopic": "edcopter"
}
```

---

## Troubleshooting
- **Not publishing?**
  - Ensure `enabled` is `true` and `brokerUrl` is correct.
  - Check that your MQTT broker is running and accessible.
  - Review EDCoPTER logs for MQTT errors.
- **Duplicate messages?**
  - The service deduplicates status messages within 1 second to avoid flooding.
- **Custom topics?**
  - Use the base topic as a prefix for all custom topics.

---

## Advanced
- **QoS and Retain**: Most messages use QoS 0. Status messages are retained for new subscribers.
- **Integration**: Use MQTT clients (e.g., Home Assistant, Node-RED, mosquitto_sub) to subscribe to topics and automate actions.

---

For more details, see the EDCoPTER documentation or contact support.