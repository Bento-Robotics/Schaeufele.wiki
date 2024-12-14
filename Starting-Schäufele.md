> [!NOTE]
> Schäufele startet seine Software automatisch via Docker.
> Alles braucht so ~30sek um vollständig hochzufahren, seid geduldig!
> > WiFi SSID: `Schaeufele`  
> > WiFi Password: `Schaeufele`  
> > Robot Username: `bento`  
> > Robot Password: `robocup`  

> [!IMPORTANT]
> Der Nummer 1 Fehler wenn es nicht Fährt: Not-Aus ist eingeschaltet oder Throttle-hebel ist auf 0 gestellt.
> **Ohne scherz, der Fehler passiert jedem dauernd, schau immer zuerst nach!**

# Lanch config ändern
> Um an den gelaunchten Nodes zu basteln,  
> verändere die launch file oder parameter unter `~/Schaeufele/container/launch-content/`,  
> und restarte den Container mit `docker restart schaeufele-ros`.  

# Manueller Override
> Um manuell software zu starten (z.B. beim Test neuer Software),
> halte das autostart-system an.  
> **Vergiss es nicht danach wieder einzuschalten!**
```shell
# Auf Schaeufele:
cd ~/Schaeufele/container
docker-compose down # software-container stillgelegt

# software test beispiel:
docker run -it --network=host --privileged --rm rosbox:robot ros2 launch bento_drive example.launch.py
# https://github.com/Bento-Robotics/rosbox

# software-container wieder herrichten
cd ~/Schaeufele/container
docker-compose up
```


# Kameras anzeigen
```shell
# Auf PC:
rqt
```
*Wenn kein Bild: Plugins > Visualization*

# Steuerung
> https://github.com/Bento-Robotics/bento_teleop
```shell
# Auf PC:
ros2 launch bento_teleop teleop.launch.py
```

***oder***

> https://github.com/Bento-Robotics/Bento-Operation
> *startet alles (inklusive Kamera-anzeige und TunnelVision)*
```shell
cd pfad/zu/Bento-Operation
nano compose.yaml #ändere robot_namespace:="bento_box" zu robot_namespace:="schaeufele"
docker-compose up
```

> [!NOTE]
> *Zum Fahren muss noch enable gedrückt werden*



# QR-code leser
> https://github.com/bento-Robotics/tunnelvision
```shell
# Auf PC/Bento-Box:
ros2 launch TunnelVision barcode_reader.launch.py
```


# Commands

## SSH
`ssh nutzer@addresse [command]`  
*Öffnet ein Terminal über eine Netzwerkverbindung*
> **Bsp.**
> ```shell
> # Wlanverbindung
> ssh bento@192.168.85.1
> ```
> ```shell
> # Kabelverbindung
> ssh bento@192.168.55.1
> ```

## Docker Exec
`podman exec [options] CONTAINER [command]`  
*Führt etwas in einem Container aus*  
> Bsp
> ```
> docker exec -it rosHumble bash
> ```
>> `-it` verbindet input und output zu dem befehl im conainer. Ohne das wird der command im Hintergrund ausgeführt  
>> `bash` ist das standard Terminalprogramm

