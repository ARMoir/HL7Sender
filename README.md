# HL7Sender

A small C# console utility for transmitting HL7 v2 messages over TCP using MLLP framing.

## Getting started

Open `HL7Sender.sln` in Visual Studio, build and run. Supply a destination host/IP, port and path to a message file when prompted. The sender adds MLLP start/end delimiters. This is a legacy test utility; use only synthetic messages and an authorized test endpoint. Do not assume production-grade transport or security.
