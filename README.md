# Telnet Appointment Manager

A raw TCP appointment server for Telnet clients. It listens on port 23, accepts text commands to add, view, edit, and delete appointments, renders an ANSI terminal interface, and persists records in a pipe-delimited text file.

## Requirements

- .NET 8 SDK
- A Telnet client
- Permission to bind to TCP port 23; on Linux this normally requires elevated privileges

## Setup and run

```bash
dotnet restore
dotnet run
```

In a second terminal, connect with:

```bash
telnet localhost 23
```

Supported commands:

```text
ADD <date> <time> <description>
VIEW
EDIT <old-description> <new-date> <new-time> <new-description>
DELETE <description>
QUIT
```

## Project structure

- `Program.cs` — TCP listener, client sessions, command parsing, and ANSI output.
- `Appointment.cs` — appointment record and text serialization.
- `AppointmentDatabase.cs` — file-backed storage operations.
- `appointments.txt` — small sample dataset used by the server.
- `TelnetAppointmentApp.csproj` — .NET 8 project configuration.

## Category

Computer Networks — Telnet and TCP Servers
