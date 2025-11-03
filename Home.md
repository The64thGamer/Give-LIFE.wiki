Welcome to Give-LIFE!

# Creating a Mod

## How Mods Work
In Godot, you can turn any open project into a .PCK file which contains all your assets, which then can be loaded into any other project as a mod. Mod assets also override in-game assets, so if there's a logo asset in res://UI/Logo.png, and you put the same file in your project, it'll override. The process is simple and easy, but Give-LIFE also adds a few additional requirements for the program to recognize your mod.

## Mod Requirements
First is that its expected that you're not trying to modify existing assets, and that you're creating Nodes, Animatables (Animatronics or other receivers of animation signals), or Maps. You'll need to format your mod as follows (and for reference, this is at the root res:// folder):

<img width="329" height="417" alt="image" src="https://github.com/user-attachments/assets/f6742f19-72ee-4ae5-80a0-79868db8fb72" />

### Starting Folder

`/Mods/(your mod name here)/` is your base mod folder. Inside it you need to have:

`Mod Icon.png` - Square aspect ratio icon file which shows in the mod list.

`Mod Thumbnail.png` - 1600x900 header image for when clicking your mod in the mod list.

`Mod Info.cfg` - config file with additional required info (details below).

`/Custom Assets/` - It is recommended you store all models, scenes, code, etc in this sub folder so any of its files don't conflict with folders Give-LIFE is trying to actually read for data.

`/Mod Directory/` - This is where specific assets will go as directed by the rest of this documentation.

### /Mod Directory/
This can contain a few different folders depending on what you want added to your mod:

`/Animatables/` - This is where any .tscn that contains an object that can remotely receive signals (like animatronics, spotlight props, TVs, speakers, etc.) should go if you intend on them being accessible and spawn-able by the player (this implementation hasn't happened yet but will)

`/Maps/` - This folder will contain your loadable maps with additional data required (details below).

`/Node Settings/` - This folder will contain links between your Animatables and any node in the game or in a mod. These let you hook up say the 'Advanced Spotlight' node to have 'My Spotlight' as a selectable option, or similar with animatronics and their movements. (details below).

## Mod Info.cfg
This contains info that will be displayed in the mod list. You can just open this in a text editor and write your variation of the following example/

```
[mods]
modtitle="Faz Anim 2"
modauthor="The 64th Gamer"
moddescription="The game, Faz Anim 2!
```

## /Mod Directory/Maps/
This folder, for each map you have, should have its own sub folder. So for Faz-Anim 2's mod directory it has the /FDs/ folder in Maps. Inside this folder you can have any of the general map data like .lmbake, .exr, etc. Only one .tscn file should be in this folder as the first one that is found will be the one chosen. Additionally, you need:

`Map Icon.png` - Square aspect ratio icon file for the Map List.

`Map Info.cfg` - Just needs the following text pasted in with whatever you want your map name to show up as:
```
[map]
maptitle="F.D's Burgers - Bots - Barcade"
```

## /Mod Directory/Node Settings/
Inside this folder will be a .json file containing dictionaries for what will appear in a given node. The name of the .json file points to which node its contents will be copied to. Let's give the Faz-Anim 2 mod example:

`Animatronic.json` - This is linking to the 'Animatronic' node in-game which sends outputs to Animatables tagged with its name. Here is what the .json contains (with some movements cut out for clarity):
```
{
  "AA_CHICA": {
    "Armature_001|Arm L Bend": 0.0,
    "Armature_001|Arm L Turn": 0.0,
    "Armature_001|Underlid L": 0.0,
    "Armature_001|Underlid R": 0.0
    }
}
```
The "AA_CHICA" is the Animatable tag, so on the Chica.tscn Animatable there will be that exact name used to recieve signals. This lets multiple different Animatables take from the same signals to do different things, for instance if I wanted to also make an Animatable for Faz-Anim 1 Chica, which does have a different set of movements, I can still have the "Armature_001|Jaw" signal output to both characters to move their jaw.

Additionally, in this instance the ": 0.0," after the name states the default state for that signal before any node is plugged into it, in this case its the starting position for the movements (instead of 1.0 which is fully extending). Give-LIFE can recognize a few different values for what to put in here:

`0.0` `1.0` - Any decimal number is treated as a 'Float' value in the node.

`false` `true` - Either of these are treated as the 'Bool' value.

`"res://Mods/Standard Nodes/Custom Assets/Node Scripts/GL_AudioType.gd"` - This is treated as an 'Audio' value, which defaults to no audio file. Other .gd scripts can also be loaded into this slot, but are currently not recognized by Give-LIFE (unless you mod that in).

`[1, 0.521496, 0.136316, 1]` - This is detected as a 'Color' value, in the format RGBA.

It is reccomended to review the code inside the game's /Mods/ folder to see what the default assets do to link with nodes, but for additional help this is also how to format the 'Advanced Spotlight.json' file for custom spotlights:
```
{
  "L_COLOR_A_CHICA": {
    "color": [0.571163, 0.910449, 0.191508, 1],
    "intensity": 0.0,
    "size": 0.3
  },
  "L_COLOR_A_FREDDY": {
    "color": [1, 0.521496, 0.136316, 1],
    "intensity": 0.0,
    "size": 0.3
  },
  "L_COLOR_A_GUEST": {
    "color": [0.792161, 0.282841, 0.989518, 1],
    "intensity": 0.0,
    "size": 0.3
  },
}
```

## /Mod Directory/Bit Charts/(whatever name).json
The `Bit Charts` folder will house .json files that contain dictionaries for RR-Engine (or other general animatronic show format) bits given a proper string title. These can be used by converters or other scripts to give additional output options.

Example:
```
{
	"1": "Jaw - Freddy",
	"2": "Head Up - Freddy",
	"3": "Eyes Right - Freddy",
	"4": "Eyes Left - Freddy",
	"5": "Eyelids Right - Freddy",
	"6": "Eyelids Left - Freddy",
	"7": "Shoulder Twist R - Freddy",
	"8": "Shoulder Twist L - Freddy",
}
```
## /Mod Directory/Actions.json
The `Actions.json` file will control what is displayed by the 'Action' button in the Node Editor. The file is formatted as an array of dictionaries, with the ability to set a script to trigger, which function to call, a single parameter to use, and what name to display to the user. This can be used to call actions that import data or modify a save. 

If your script is only performing a single action and doesn't run over multiple frames, be sure to call queue_free() at the end of the function so the object doesn't linger in code.

<img width="237" height="281" alt="image" src="https://github.com/user-attachments/assets/9386000d-ecee-49a5-aeaf-acd1d5d6eea6" />

Example:
```
[
	{
		"script": "res://Mods/XSHW Converter/Custom Assets/Scripts/XSHW_To_GLST.gd",
		"displayname": "Import .fshw",
		"function": "convert_file_with_prompt",
		"parameter": "Faz Anim (FNaF 1)"
	}
]
```

## Creating Your Mod
It is recommended to download the Give-LIFE project source code and build directly off of the in-project /Mods/ folder (there are two built-in mods in there already for reference), which will automatically load into the game. This lets you test immediately against actual code to ensure your mod will function.

## Exporting a PCK
Once you are ready to test, go to `Project>Export` and add either a Linux or Windows preset (it doesn't matter which). In the export settings on the side panel, find the `Resources` tab. In the `Export Mode` set it to `Export selected resources (and dependencies`. Here make sure only the `/Mods/` folder is only checked, with also the `Faz Anim 2` and `Standard Nodes` sub-folders unchecked (or any mod folders that are not your mod, we don't want to duplicate data). Below in the `Filters to export non-resource files/folders`, add `*.cfg,*.json` to the list.

First hit `Export PCK/ZIP` and save it as specifically a ZIP, then open the ZIP and confirm just your files are present. Take note of any files that change name, as if you're using any scripts that call FileAcess, you should instead call Resource.Load to prevent the name change from messing anything up.

Now hit `Export PCK/ZIP` and save it as a PCK file. This file will be what you import when loading it into the in-game mod list. If the mod doesn't show when importing, it may have been auto-deleted due to issues. Open a fresh project of the game without your internal mod and try loading it there to see what the console output says.

# Making an Animatable Model

## Posing / Animations
When getting your animatable model ready, ensure that its default/rest pose is of the intended natural pose of the character, instead of it being in a T-Pose or A-Pose. Each animation that can be used needs to start at that resting pose as well (just keyframe which bones will be animated in that particular animation), and then whichever is the last keyframe in that sequence will be considered the 'end' of that animation. It is recommended to have each animation end on the same keyframe for ease of testing.

Due to how Godot blends animations together, be aware some combinations of parent and child bones moving on multiple animations can cause a sort of desync that has the combined movement not directly align to where both poses would realistically meet.

# Using Pico 2W + Waveshare Pico-Server-Driver
This section goes over using Give-Life to control real servos over Wi-Fi using the Pico2W, a servo board, a power supply, and some servos.

## What you need
1. ($16) Raspberry Pi Pico 2W: Yes, the 2W, for Wi-Fi, not just the 2. I wanted to make this dumb easy so I recommend getting one with pre-soldered headers. If you don't know what that is, look for the one with metal pins sticking out around its edges instead of just holes.
<img width="1204" height="592" alt="image" src="https://github.com/user-attachments/assets/14b89d7c-2851-42e1-81a3-5bb73f66236a" />
2. ($16) Waveshare Pico-Servo-Driver: This is a board the Pico drops into that gives you outputs for your servos. <img width="1221" height="565" alt="image" src="https://github.com/user-attachments/assets/1d1cead4-80c4-49be-98f7-6a0e971d5f3c" />
3. ($3-5 each) MG90S Micro Servo Motor (any amount up to 16 total)
<img width="1210" height="479" alt="image" src="https://github.com/user-attachments/assets/dcd6f23a-bf91-4f72-b038-4337ec0fbb06" />

4. ($10-20) 5V, 5A power supply with good regulators and filters on it for handling servos. This I haven't actually bought and tested yet so tread lightly. You'll need whatever to get this plugged into the board and wall-socket as well which I haven't gotten to yet either. Do your own research for now. :)
<img width="1222" height="624" alt="image" src="https://github.com/user-attachments/assets/7bbbe20f-4b92-4d16-a1fe-73dd19058d8a" />
5. ($1-10,000,000,000) A functioning PC that can run Give-Life

## Using your boards
1. Connect the Pico to the Waveshare Servo-Driver. I assume you got the pre-soldered headers, if not, solder them on now and then connect. :) The board has an indicator for which orientation is needed to plug it in.
2. If you need the board to just be tested off the power of the USB plug (which only supports a single servo and may still freeze up with intense use), move the yellow jumper pin next to the On->Off switch from 'VIN' to 'CFG'. Or vice versa if for some reason your board is already set in USB power mode.
3. If you're using full power, connect your power supply and Servo Board VIN terminals together for power.

## Setting up your Pico
1. Install Thonny
2. Plug in Pico 2W
3. In bottom right corner of Thonny, click the menu and select `MicroPython (Raspberry Pi Pico)`
4. At the top of Thonny, select `View` > `Files`
5. Create a new file in the `Raspberry Pi Pico` section called `main.py` (this auto-runs the script on normal boot)
6. Paste the following into main.py:
```
# main_static_ip.py
import network
import socket
import json
import time
from machine import Pin, PWM

# === User Configuration ===

# Network configuration
SSID = "YourWifiNetworkName"
PASSWORD = "YourWifiPassword"
NETWORK_PREFIX = "192.168.12"

# For each servo index 0-15, define (min_angle, max_angle)
# Angle in degrees. Example: servo0 moves from 10° to 170°
NUM_SERVOS = 16
servo_ranges = [
    (0, 180),  # servo0
    (0, 180),  # servo1
    (0, 180),  # servo2
    (0, 180),  # servo3
    (0, 180),  # servo4
    (0, 180),  # servo5
    (0, 180),  # servo6
    (0, 180),  # servo7
    (0, 180),  # servo8
    (0, 180),  # servo9
    (0, 180),  # servo10
    (0, 180),  # servo11
    (0, 180),  # servo12
    (0, 180),  # servo13
    (0, 180),  # servo14
    (0, 180),  # servo15
]

MIN_PULSE_MS = 0.5
MAX_PULSE_MS = 2.5
PERIOD_MS = 20.0

# Static IP settings
HOST_ID        = 158
DNS_SERVER     = "8.8.8.8"
LISTEN_PORT    = 8080

LISTEN_PORT = 8080

# === Setup WiFi with static IP ===
STATIC_IP   = f"{NETWORK_PREFIX}.{HOST_ID}"
SUBNET_MASK = "255.255.255.0"
GATEWAY     = f"{NETWORK_PREFIX}.1"
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.ifconfig((STATIC_IP, SUBNET_MASK, GATEWAY, DNS_SERVER))
print("Connecting to WiFi…")
wlan.connect(SSID, PASSWORD)
while not wlan.isconnected():
    time.sleep(0.5)
print("Connected! IP:", wlan.ifconfig())

# === Setup servos ===
servos = []
for i in range(NUM_SERVOS):
    pwm = PWM(Pin(i))
    pwm.freq(50)
    servos.append(pwm)
print("Initialized {} servos".format(NUM_SERVOS))

def angle_to_duty_u16(angle):
    pulse_ms = MIN_PULSE_MS + (MAX_PULSE_MS - MIN_PULSE_MS) * (angle / 180.0)
    duty = int((pulse_ms / PERIOD_MS) * 65535)
    return duty

def set_servo_value(servo_index, value_norm):
    print(f"set_servo_value: index={servo_index}, value_norm={value_norm}")
    if servo_index < 0 or servo_index >= NUM_SERVOS:
        print("  >> Servo index out of range:", servo_index)
        return
    min_ang, max_ang = servo_ranges[servo_index]
    value_norm = max(0.0, min(1.0, value_norm))
    target_angle = min_ang + (max_ang - min_ang) * value_norm
    duty = angle_to_duty_u16(target_angle)
    print(f"  >> Servo{servo_index} → angle={target_angle:.1f}°, duty={duty}")
    servos[servo_index].duty_u16(duty)

def handle_post(body_str):
    print("handle_post received body:", body_str)
    try:
        obj = json.loads(body_str)
    except Exception as e:
        print("  >> JSON parse error:", e)
        return "ERR_JSON"
    for idx in range(NUM_SERVOS):
        key = f"servo{idx}"
        if key in obj:
            try:
                val = float(obj[key])
                set_servo_value(idx, val)
            except Exception as e:
                print(f"  >> Value error at {key}: {e}")
    return "OK"

# === HTTP server ===
addr = socket.getaddrinfo("0.0.0.0", LISTEN_PORT)[0][-1]
s = socket.socket()
s.bind(addr)
s.listen(1)
print("Listening on", addr)

while True:
    cl, addr = s.accept()
    print("Client connected from", addr)
    try:
        cl_file = cl.makefile('rwb', 0)

        # --- Read request line ---
        request_line = cl_file.readline()
        print("  >> request_line:", request_line)

        # --- Read headers and determine Content-Length ---
        content_length = 0
        while True:
            line = cl_file.readline()
            if not line or line == b'\r\n':
                break
            if line.lower().startswith(b'content-length:'):
                content_length = int(line.split(b':')[1].strip())

        # --- Read body exactly ---
        body = cl_file.read(content_length) if content_length > 0 else b''
        print("  >> body bytes:", body)

        # --- Handle POST ---
        if request_line and b"POST" in request_line:
            result = handle_post(body.decode())
            response_body = result + "\r\n"
        else:
            response_body = "Use POST JSON\r\n"

        # --- Send complete HTTP response with headers ---
        response = (
            "HTTP/1.1 200 OK\r\n"
            "Content-Type: text/plain\r\n"
            "Content-Length: {}\r\n"
            "Connection: close\r\n"
            "\r\n".format(len(response_body))
        )
        cl.send(response.encode() + response_body.encode())

    except Exception as e:
        print("Server error:", e)
    finally:
        cl.close()
        print("Client connection closed")
```
7. Modify the script for your needs. All of the relevant variables are at the top. I'll explain them past what the comments say for clarity:
* `SSID = "YourWifiNetworkName"` <- Yes your wifi name
* `PASSWORD = "YourWifiPassword"` <- Yes your wifi password
* `NETWORK_PREFIX = "192.168.12"` <- This should stay like this. If nothing is working, check your Godot logs for "found this list of local addresses", and if it selected to use anything else but 192.168.12, you'll need to set this to it.
* `servo_ranges = (0, 180),  # servo0 etc etc` This is the angle range your servo will convert the 0.0-1.0 output to. It is recommended you make these smaller (like 30-45)
8. Now run Give-Life, add the `GL Board` node, and move its values around. You can now run the main.py script in Thonny to ensure both the logs look correct and if the servo works.
 
## Results
If all works out, you can now just plug the card directly into power and it'll auto-connect to your Wi-Fi and begin looking for any incoming requests to change servo positions. Be aware there may be delays with your Wi-Fi, so adding delays to audio output or anything needed directly on the PC may be required to be tuned. Rapidly turning the device/script on and off may also cause it to hang, thinking there's already a device listening on port :8080, so just give it a second if it doesn't do anything. It also can take a few seconds to connect to the network when plugging in.

