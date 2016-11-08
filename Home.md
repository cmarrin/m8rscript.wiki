# Welcome to the m8rscript wiki

## A new IoT scripting language

As it's name implies, m8rscript is a scripting language which follows C style syntax. But it's much more than that. It's designed to be a system for Internet of Things devices like the ESP8266. In fact right now it runs only on the ESP8266 and the Mac, for debugging purposes. The language allows high level access to the features of IoT platforms: Wifi, Web, sensors, and general purpose computing.

But why make yet another scripting language? There are already tons of scripting language systems out there in use on the ESP8266. But almost all are attempts at making a tiny version of an existing complete language (Lua, JavaScript, Python). The result is either a crippled version or one that just barely fits in memory and crashes regularly.

I wanted to make a new language whose capabilities were tuned to the capabilities of the platform. I also wanted to make one that had familiar syntax (e.g., C) and modern features (e.g., OOP, block scoping). But which didn't try to duplicate all the features of a language like JavaScript or Python. These languages have great features and run well on full size computers. But on a small, memory constrained platform you need to trim down the features and expectations of the language.

m8rscript is pretty general purpose, it can be used for many things. But it is very tuned to the abilities and feature set of the ESP8266. When you flash the firmware onto a new part it comes up in a Smart Config mode where it listens for a special UDP packet telling it the ssid and password of a wifi network. You run an app on an iPhone, Android or laptop to send this packet and the device connects to your network, gives itself a default Bonjour name and you're ready to write scripts. So it assumes your application needs wifi, but not much else.

The system comes with a macOS app which is used to write scripts, test them in a built-in simulator and then communicate with ESP8266 devices to upload the scripts and start them running. 