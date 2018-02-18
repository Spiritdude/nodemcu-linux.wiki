# Introduction

NodeMCU/Linux aims to target following hardware running a Debian-based Linux:
- Raspberry Pi 3, Raspberry Pi Zero (Raspbian)
- Orange Pi Zero, Lite, etc (Armbian)
- NanoPi Nano, etc (Armbian)

# Modules
Following modules are aimed to implement NodeMCU for a Linux platform based on NodeMCU/ESP8266 module API.



## adc
## ads1115
## adxl345
## am2320
## apa102
## bit
## bme280
## bmp085
## coap
## cron
## crypto
## dht
## ds18b20
## encoder
## enduser setup
## file
Should be fairly easy with `io` module.
## gdbstub
## gpio
- https://github.com/vsergeev/lua-periphery
- https://github.com/Tieske/rpi-gpio assumes Raspberry Pi 
## hdc1080
## hmc5883l
## http
- partial Lua implementation exists at https://github.com/Spiritdude/nodemcu-shell/blob/master/lib/http.lua (depends on `net` module)
## hx711
## i2c
- https://github.com/vsergeev/lua-periphery
## l3g4200d
## mcp4725
## mdns
## mqtt
## net
## node
Central module
* node.bootreason()	Returns the boot reason and extended reset info.
* node.chipid()	Returns the ESP chip ID.
* node.compile()	Compiles a Lua text file into Lua bytecode, and saves it as .
* node.dsleep()	Enters deep sleep mode, wakes up when timed out.
* node.flashid()	Returns the flash chip ID.
* node.flashsize()	Returns the flash chip size in bytes.
* node.heap()	Returns the current available heap size in bytes.
* node.info()	Returns NodeMCU version, chipid, flashid, flash size, flash mode, flash speed.
* node.input()	Submits a string to the Lua interpreter.
* node.output()	Redirects the Lua interpreter output to a callback function.
* node.restart()	Restarts the chip/device
* node.restore()	
* node.setcpufreq()	Change the working CPU Frequency (for Allwinner H2/H3)
* node.sleep()	Put NodeMCU in light sleep mode to reduce current consumption.
* node.stripdebug()	Controls the amount of debug information kept during node.
* node.osprint()	Controls whether the debugging output from the SDK is printed.
* node.random()	This behaves like math.
* node.egc.setmode()	Sets the Emergency Garbage Collector mode.
* node.task.post()	Enable a Lua callback or task to post another task request.

## ow (1-Wire)
## pcm
## perf
## pwm
## rc
## rfswitch
## rotary
## rtcfifo
## rtcmem
## rtctime
- Lua implementation exists at https://github.com/Spiritdude/nodemcu-shell/blob/master/lib/rtctime.lua
## si7021
## sigma delta
## sjson
## sntp
* sntp.sync()	Attempts to obtain time synchronization.
* sntp.setoffset	Sets the offset between the rtc clock and the NTP time.
* sntp.getoffset	Gets the offset between the rtc clock and the NTP time.

## somfy
## spi
- https://github.com/vsergeev/lua-periphery
## struct
## switec
## tcs34725
## tls
## tm1829
## tmr
* tmr.alarm()	This is a convenience function combining tmr.
* tmr.create()	Creates a dynamic timer object.
* tmr.delay()	Busyloops the processor for a specified number of microseconds.
* tmr.interval()	Changes a registered timer's expiry interval.
* tmr.now()	Returns the system counter, which counts in microseconds.
* tmr.register()	Configures a timer and registers the callback function to call on expiry.
* tmr.resume()	Resume an individual timer.
* tmr.resume_all()	Resume all timers.
* tmr.softwd()	Provides a simple software watchdog, which needs to be re-armed or disabled before it expires, or the system will be restarted.
* tmr.start()	Starts or restarts a previously configured timer.
* tmr.state()	Checks the state of a timer.
* tmr.stop()	Stops a running timer, but does not unregister it.
* tmr.suspend()	Suspend an armed timer.
* tmr.suspend_all()	Suspend all currently armed timers.
* tmr.time()	Returns the system uptime, in seconds.
* tmr.unregister()	Stops the timer (if running) and unregisters the associated callback.
* tmr.wdclr()	Feed the system watchdog.
## tsl2561
## u8g
## u8g2
## uart
- https://github.com/vsergeev/lua-periphery
## ucg
## websocket
- https://github.com/lipp/lua-websockets
## wifi
## wps
## ws2801
## ws2812
## xpt2046


