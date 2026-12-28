# GoodWe Monitor

A touchscreen for your wall or desk that shows what your GoodWe solar, battery and EV charger are doing, live.

It reads your devices over your own home network. There's no cloud, no account and no subscription.

> **Unofficial.** This is a free hobby project. It isn't made, endorsed or supported by GoodWe.

> **Early version.** It has been tested in a simulator and against readings from one real system with a **GoodWe GW9.99K-EHB-AU-G11** inverter and a **GoodWe GW7K-HCA-20** (HCA G2) EV charger, but **it hasn't been tested on the screen itself yet**. The download will be added here once it has.

![Live power flow](pictures/now.png)

| | |
|---|---|
| ![Every day since you installed it](pictures/history.png) | ![What your solar earns and saves](pictures/revenue.png) |
| ![Inverter page, showing a GW9.99K-EHB](pictures/inverter.png) | ![Today's totals](pictures/today.png) |
| ![EV page, with a GW7K-HCA-20 charging](pictures/ev.png) | ![Connections, with the HCA G2 charger online](pictures/connections.png) |

*The pictures show the equipment it was tested with, a GW9.99K-EHB inverter and a GW7K-HCA-20 EV charger. The readings, serial numbers and addresses are made up. Your screen shows the models of your own inverter and charger.*

## Will it work with my system?

**The screen:** you need a **Waveshare ESP32-S3-Touch-LCD-7** (800 × 480). It won't run on other screens.

| Equipment | Works? |
|---|---|
| GoodWe **GW9.99K-EHB-AU-G11** hybrid inverter | Yes. Made for this model and tested against its readings |
| Other sizes of GoodWe EHB hybrid inverter | Should work, not tested yet |
| Other GoodWe hybrids with the same data format (ET, EH, BT, BH, and second-generation ES and EM) | Should work, not tested yet |
| First-generation GoodWe ES, EM and BP battery inverters | **Experimental.** Not tested on a real one |
| GoodWe solar-only inverters (DNS, XS, MS, DT) | **Experimental.** Not tested on a real one. Home use, grid and money figures need a GoodWe grid meter |
| GoodWe **GW7K-HCA-20** EV charger (HCA G2, 7 kW), firmware V6 or newer | Yes. Tested against its readings. Optional |
| Other HCA G2 chargers: GW11K-HCA-20 and GW22K-HCA-20 | Should work, not tested yet |
| Other brands | No |

The inverter needs its GoodWe WiFi/LAN stick on the same network as the screen. Time zones are for Australia and New Zealand for now, and money is shown in dollars and cents.

**Experimental** means the readings are decoded from the open-source [goodwe](https://github.com/marcelblijleven/goodwe) project's notes and checked against its sample data, but never on a real inverter. Compare the figures with SEMS+ before you rely on them. On ES, EM and BP models, today's grid and battery totals are added up by the screen, so they miss any time it's switched off. Solar-only inverters switch off at night, so their readings pause until morning.

If you try it on an untested model, please tell me how it goes under **Issues**. Leave out passwords and serial numbers. The INVERTER and EV pages show serial numbers, so cover them in photos.

## Install

You need a computer with **Chrome or Edge**, and a USB-C data cable.

1. Download **GoodWeMonitor-install.bin** from the [latest release](../../releases/latest).
2. Plug the screen into the computer. If it has two USB-C ports, use the one marked **UART**.
3. Open https://espressif.github.io/esptool-js/ and click **Connect**. Choose the screen's port.
4. Set **Flash Address** to `0x0`, choose the file, and click **Program**.
5. When it finishes, unplug the screen and plug it back in.

If no port appears, install the CH34x driver linked from Waveshare's page for the screen. If Connect fails, hold the **BOOT** button while you click it.

## Set it up

Everything is done on the screen, under **SETUP**:

1. **Connections:** choose your Wi-Fi. The inverter is found by itself. If it isn't, type in its IP address from your router. **Inverter type** is best left on **Automatic**, which tries each type and keeps the one that answers properly. If the readings don't appear, try choosing your type by hand.
2. **EV charger (optional):** turn on **Modbus TCP** for the charger in the SolarGo app, then enter its IP address. The EV page works out the charger's model from the size it reports.
3. **Weather location** and **Time zone**.
4. **Tariffs:** copy the rates from your electricity bill. Do this early, because money is only counted from then on.
5. **Solar:** the size of your panels, and which way each input faces. The inverter's maximum output is usually filled in for you. Inputs with nothing connected disappear by themselves after a few sunny days, or mark them **Not used** straight away. The inverter's name is filled in too, but it may be cut short. Type the full one under **Inverter name** if you like.

Give the inverter stick and charger a reserved IP address in your router, so they don't move.

![Choosing the inverter type](pictures/inverter-type.png)

If a device doesn't answer at the right address, ask your installer whether its **Modbus ID** was changed from GoodWe's usual 247. You can set it on the same screen as the IP address.

## Updates

Under **SETUP › Screen & updates › Firmware**, tap **Check now**, or choose **Install at night**. Your settings and history are kept.

You can also download **GoodWeMonitor.bin** from the [latest release](../../releases/latest) and send it to the screen from a browser. The Firmware page shows the address and the code to type.

Installing over USB again clears your settings and money totals. **Erase Flash** clears your history too.

## Case and stand

The [case-and-stand](case-and-stand) folder has two files to 3D print:

| File | Size |
|---|---|
| `case.3mf`: case with "Goodwe monitor" letters as a separate colour | 198 × 135 × 27 mm |
| `stand.3mf`: desk stand | 163 × 148 × 130 mm |

![Case and stand](pictures/case-and-stand.png)

The files suggest 3 walls and 15% infill. Four screws join the stand to the back of the case, through holes about 4 mm wide.

The case is adapted from [Waveshare 7 inch Touch LCD - WIP](https://www.printables.com/model/1919693-waveshare-7-inch-touch-lcd-wip) by [CaptCanadaMan](https://www.printables.com/@CaptCanadaMa_4953344), used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). **Changes made:** a wider front edge below the screen, with "Goodwe monitor" lettering, and matching air vents and a cable slot through the wall behind it. The designer hasn't endorsed this project.

## Good to know

- It only reads from your inverter and charger. It never changes their settings.
- Your Wi-Fi password, readings and history stay on the screen.
- It uses the internet for the clock, the weather and updates. The weather service receives the location you set.
- The inverter stick answers one device at a time. If you also use Home Assistant or similar, set **Read devices** to a longer time.
- Money figures are estimates. Your electricity bill is the official one.

## Licence and credits

Free to use, but not to change, sell or republish. See [LICENSE.txt](LICENSE.txt). The original case design keeps its own, more open licence (CC BY 4.0).

Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0). Knowledge of how the devices send their readings comes from the open-source projects [goodwe](https://github.com/marcelblijleven/goodwe) and [goodwe-ev-modbus](https://github.com/ondrej111/goodwe-ev-modbus). The other software it's built with is listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
