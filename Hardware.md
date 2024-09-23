Schäufele's hardware is designed around a Raspberry Pi and the motor controller shield and modules by EduArt.

# Side view

![side view of Schäufele without enclosure, with numbered components](images/Schaeufele%20Internals%201.jpg)  
![bottom view of Schäufele without enclosure, with numbered components](images/Schaeufele%20Internals%202.jpg)  

> 1. Raspberry Pi 5 *(with cooler)*
> 2. EduArt shield, motor controllers and power management board
> 3. Batteries
> 4. MT30 battery connectors
> 5. Crap camera
> 6. Less crap, loosely connected camera *(wobbly contact)*
> 7. Flipper rotation motors
> 8. Track motors


# Electronics

The power management board routes power to motor controllers and the shield it is on top of, and connects the power switch, start button and emrg-stop.  
The shield produces 5v for all other electronics.

```
 ❲power management board❳─┬─┬─❲Emrg-Stop button❳
                         │ └───❲enable signal❳
                         ├───❲Start button❳
                         └───❲Power switch❳

  ⦗battery⦘━━⦗fuse⦘━┳━⦗power management board⦘━┳━⦗EduArt shield⦘━━⦗5V [Raspi & Sensors]⦘
                  ┗━⦗charging port⦘          ┗━⦗Motor controllers⦘
```

## Battery, Charging & Fuse
> [!NOTE]
> Fuse: 4~7A slow-blow (träge)
> Battery: 6s1p, self-balancing
> Battery charging: max 25.2v @ 3A, recommend: 25v @ 2A

Charging is done via the yellow XT60 connector that dangles around.
A suitable battery charger or lab bench PSU is used for charging.

> [!CAUTION]
> The fuse protects the battery, incorrect voltage or reverse polarity on the charging port can still fry Schäufele's electronics!

> **If using lab bench PSU**:
> 1. Set PSU to desired charging voltage, then set current to 0A
> 2. Connect battery *(as current is off, reverse polarity will only short the battery and blow the fuse)*
> 3. Turn on PSU and turn up current to desired charging current


# Networking

## Wi-Fi
For now the Pi5's integrated wifi module generates a Network using NetworkMannager's `shared` mode.
In future this will become a m.2 PCIe wifi card. *see [Software/PCIe Wi-Fi](./Software#pcie-wifi)*
> SSID: Schaeufele
> Passwd: Schaeufele
> IP address: 192.168.56.1

> [!NOTE]
> You **will** experience interference when operating in a noisy environment (e.g. competitions).  
> consider using an ethernet tether.

## Ethernet
The ethernet port on the Pi can be used.
