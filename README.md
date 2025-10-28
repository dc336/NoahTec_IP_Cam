# NoahTec Camera Hardware & Firmware
### Based on Anyka Firmware
Search Amazon for IP Camera > Sort by Cheapest > Find this magnificently cheap PTZ Cloud Camera from *China*

Despite the manufacture's website claiming Katy, TX. The [trademark information](https://uspto.report/TM/97046307) shows Shenzhen Juxing Electronics Co., Ltd. Shenzhen China

![Camera](https://i.imgur.com/ikZigTW.png)

![Camera bottom](https://i.imgur.com/xO2FU8X.png)

**[Microcontroller](https://imgur.com/a/YWm63Dd):** Anyka AK3918EN080-V200
- ARM9 class
- 64MB DDR2
- Hardware encoding for MJPEG/H.264

**[Flash Storage](https://i.imgur.com/1vjcu7F.png):** GD25Q64CSIG
- NOR Flash
- SOP-8
- 8 MB Storage
- [Datasheet](https://uploadcdn.oneyac.com/attachments/files/brand_pdf/gigadevice/01/5B/GD25Q64ESIGR.pdf)


### The setup
Magnet wires connected to jumper wires for convenient access to UART pins. Flash chip can be reliable read/written to via CH341A and a sop8 clip without extraction
![Janky setup](https://i.imgur.com/aSjiU7D.png)

Filesystems extract via Binwalk
