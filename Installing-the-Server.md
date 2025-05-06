# Installing the Server

## IMPORTANT: Download .NET
VoiceCraft Server relies on .NET 9.0.
Go to [The .NET download page](https://dotnet.microsoft.com/en-us/download) and follow the installation steps.

## Downloading the server
Navigate to the [Releases](https://github.com/AvionBlock/VoiceCraft/releases) page and select the latest available version for your operating system.

The downloads are formatted as "VoiceCraft.***Server***.[**OPERATING SYSTEM**].[**CPU ARCHITECTURE**].zip"
*For most users x64 will be fine for "CPU ARCHITECTURE"*

Also download the files:
- VoiceCraft.Addon.BP.zip - Behaviour pack addon for BDS.
- VoiceCraft.Addon.RP.zip - Resource pack addon for BDS.

If you do not have a bedrock dedicated server already running. You can download the appropriate file here https://www.minecraft.net/en-us/download/server/bedrock.

Once downloaded. Extract all the downloaded files.

## Installing the addon
To install the addon you will need to put it onto a pre-existing world. There are 2 ways to go about this. First is to install the addon onto minecraft then add it onto a world then export that world or the second is to do it manually.

If you are doing it manually. Here are the steps below:

1. Navigate into the folder of your world and create or open `world_behavior_packs.json` file.
2. Inside `world_behavior_packs.json` file and add the following content:
```json
{
  "pack_id" : "87b49038-e613-4216-b265-6101b83376e2",
  "version" : [ 1, 0, 4 ]
 }
```

your file should look like this in case you have just created the file for the first time:
```json
[
 {
  "pack_id" : "87b49038-e613-4216-b265-6101b83376e2",
  "version" : [ 1, 0, 4 ]
 }
]
```
3. Create a folder inside your world folder called `behavior_packs`.
4. Paste the addon folder inside of the `behavior_packs` folder. The directory to the addon folder must look like this. `yourworld/behavior_packs/VoiceCraft.Addon.BP/`. It must not look like `yourworld/behavior_packs/VoiceCraft.Addon.BP/VoiceCraft.Addon.BP/` etc...
5. Do all the same steps above for the resource pack. Except change the `"pack_id"` to `"8fb7c496-069b-42f0-9a37-9de4d59d01ea"` for the `world_resource_packs.json` and name any new file/folder creations to `resource`.

### Enabling @minecraft/server-net module
To enable the `@minecraft/server-net` module. Navigate to `YourServer/config/default/permissions.json` and replace the contents of the file with
```json
{
  "allowed_modules": [
    "@minecraft/server-gametest",
    "@minecraft/server",
    "@minecraft/server-ui",
    "@minecraft/server-admin",
    "@minecraft/server-editor",
    "@minecraft/server-net"
  ]
}
```

## Starting the server
Navigate inside your extracted `VoiceCraft.Server` folder and double click on
`VoiceCraft.Server.exe` (Or run the `Voicecraft.Server` binary if using Linux).
This will start the server. However, if for some reason a console window pops
up and disappears instantly, this most likely means you have not installed the
.NET 9.0 Drivers. Please navigate to the top of this page to find the link to
install the .NET 9.0 drivers.

If the server does not start, this means one of the `ServerProperties.json` is invalid or the MCComm failed to start due to not being able to bind to its port. If this happens either run the server as administrator or allow the MCComm port connection through the netsh CLI (Applies to windows only).

Once started. You will also need to port forward the appropriate ports listed in ServerProperties.json. You do not need to port forward MCComm port unless you explicitly need to connect an external minecraft server to the VoiceCraft server. Instructions Below...

## Linking the servers
Once both servers are up and running. Join the minecraft server through minecraft and type the following command in chat. `!connect <yourserverIP> <MCCommPort> <ServerKey>` (Your server key is given to you in the VoiceCraft console when you start it). 

If you are trying to link the minecraft server to a VoiceCraft server that is hosted on an external machine. You must input the IP address to that machine that can be found by going to https://www.whatismyip.com/ and copying your public IPV4 address. If both the VoiceCraft server and the minecraft server are hosted on the same machine. You can type in the following address `127.0.0.1` or `localhost`.
