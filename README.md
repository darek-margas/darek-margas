# Darek Margas

Infrastructure engineer. I build AI agents that operate real systems (telephony, monitoring, configuration management) and keep a human in control of what they do.

## What I am working on

- **[AI on the Line](https://github.com/darek-margas/ai-on-the-line): Jenny, a conversation agent that for now lives on a phone line.** She is given a goal, a few questions and a list of what she may say, and she talks to a stranger until the questions are answered or it is clear they won't be.

  Calling out, you describe the errand to an LLM client, which finds the numbers, writes a brief for each call and places it through MCP tools. Jenny gets through keypad menus and voice bots, stays silent through hold music, talks to whoever picks up, and comes back with answers, notes and a transcript that says which line each answer came from.

  Answering, she screens my calls: takes messages, keeps salespeople talking, and does not drop her instructions when a caller tells her to.

  A campaign ties several calls to one purpose. When a business rings back, she knows the purpose and the questions and nothing about who was rung. Which call the callback belongs to is worked out in code after the caller hangs up, and a return call waits for my approval.

  Two models are kept apart. The one on the phone holds only the brief for that call and has no tools. The one with tools never hears a caller. Calls to new numbers wait for my approval, and Jenny says she is an AI when asked and never books or pays.

  Asterisk (AudioSocket and AMI), Whisper and Piper over Wyoming, voice activity detection, barge-in, real keypad presses. One container with a page for every call.
- **Agent-assisted incident investigation.** MCP servers that connect an LLM to log search, monitoring, virtualisation and configuration management, so alerts, logs and config changes are correlated in minutes. Read-only by default; changes go through review.
- **Retrieval over documentation.** Wiki content extracted, indexed and queried through a locally hosted model.

## Selected repositories

| Repository | What it is |
|---|---|
| [ai-on-the-line](https://github.com/darek-margas/ai-on-the-line) | Jenny: give her a goal and she phones the place, gets past the menu and the hold music, talks to whoever answers and reports back. She also answers my calls, keeps salespeople talking, and takes the answers when a business rings back |
| [esphome-tesla-ble-multi](https://github.com/darek-margas/esphome-tesla-ble-multi) | Local Bluetooth control of several Teslas from one ESP32 in Home Assistant, set up with just the VIN, with verified replies from the car |
| [wifi-association-presence](https://github.com/darek-margas/wifi-association-presence) | Who is home and in which room, from the access points you already have |
| [ha-pvoutput-uploader](https://github.com/darek-margas/ha-pvoutput-uploader) | Home Assistant readings to PVOutput with local recording and upload recovery; in the HACS default list |
| [wattledger](https://github.com/darek-margas/wattledger) | ESPHome energy monitor as an autonomous meter of record (early development) |
| [tesla-ble-fleet](https://github.com/darek-margas/tesla-ble-fleet) | One Home Assistant device per car across several ESP32s (design stage) |
| [json-graylog-tcp-logger](https://github.com/darek-margas/json-graylog-tcp-logger) | Small C process that pipes Apache logs to Graylog over TCP without ever blocking the web server |

## Background

Long experience running production infrastructure: Linux, ZFS, MySQL replication, Puppet, network configuration management, Java application servers. Electronics and embedded systems since childhood, which is why much of the above ends at a device.

## Contact

Open an issue on the relevant repository.
