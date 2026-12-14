#  Это форк [romasku/tuya-zigbee-switch](https://github.com/romasku/tuya-zigbee-switch)

#   Добавленные изменения:
 добавлен обратный отсчет (Countdown), изменения в версии1.1.03 
<br>
#   Установка:
<p>
 
**1.**  Скачать новый **switch_custom.js** из  [converters/](./zigbee2mqtt/converters/)
</p><p>
 
**2.** Настроить OTA в zigbee2mqtt 
<br><br>
 <picture>
   <img src="./docs/.images/OTA.png" />
 </picture>
<br><br> 
cсылки для установки по аналогии:
<br> 

```
https://raw.githubusercontent.com/Lisssssssssssss/tuya-zigbee-switch/refs/heads/main/zigbee2mqtt/ota/index_router.json
```

```
https://raw.githubusercontent.com/Lisssssssssssss/tuya-zigbee-switch/refs/heads/main/zigbee2mqtt/ota/index_router-FORCE.json
```


```
https://raw.githubusercontent.com/Lisssssssssssss/tuya-zigbee-switch/refs/heads/main/zigbee2mqtt/ota/index_end_device.json
```

```
https://raw.githubusercontent.com/Lisssssssssssss/tuya-zigbee-switch/refs/heads/main/zigbee2mqtt/ota/index_end_device-FORCE.json
```
</p><p>
 
**3.** Выставить таймер отключения в секундах

... вот например обратный таимер на 5 сек.

<br>
 <picture>
   <img src="./docs/.images/timer.png" />
 </picture>
<br><br><br>
</p>

#  Все остальное без изменений...
<br><br><br><br><br>

# 🔓 Потдерживаемые устроиства Tuya Zigbee 

- Поддержка **160+** устроиств [supported_devices.md](./docs/supported_devices.md)
- добавление новых устроиств: [contribute/porting.md](./docs/contribute/porting.md)



## 📲 Installation

If your device is already on [**supported_devices.md**](./docs/supported_devices.md), the firmware can be **installed**:

- wirelessly on Z2M / ZHA (only Telink devices): [updating.md](./docs/updating.md)
- by wire: [flashing/](./docs/flashing/)

Otherwise, check [contribute/porting.md](./docs/contribute/porting.md).

## 📑 Documentation

**Information and diagrams are available in [docs/](./docs/)**

Some quick links:
- ❓ [**faq.md**](./docs/faq.md) ⬅ *Troubleshoot*
- 🚨 ️[known_issues.md](./docs/known_issues.md)
- 📝 [changelog_fw.md](./docs/changelog_fw.md)
- 🛠️ [contribute/](./docs/contribute/)
- ⚙️ [usage/](./docs/usage/)
  - [endpoints.md](./docs/usage/endpoints.md) 
  - [change_device_type.md](./docs/usage/change_device_type.md)

