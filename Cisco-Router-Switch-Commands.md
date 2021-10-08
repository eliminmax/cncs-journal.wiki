NOTE: All listed commands begin with a prompt. The prompt is not actually part of the command, and should not be typed out. All prompts end with `#` or `>`. The former indicates privileged access. In more specific modes, the mode will be listed between the device name and the prompt end (e.g. `SW0(config)#`)

### Gain privileged access
```IOS
SW0>enable
SW0#
```

### Enter configuration mode
```IOS
SW0#configure terminal
SW0(config)#
```

### Create VLAN
For a VLAN #100 with the name `VLANNAME100`, run the following:
```IOS
SW0(config)#vlan 100
SW0(config-vlan)#name VLANNAME100
SW0(config-vlan)#exit
```

### Edit a range of interfaces
To run the same commands for FastEthernet0/2, FastEthernet0/3, and FastEthernet0/4, run the following:
```IOS
SW0(config)#interface range FastEthernet 0/2-4
SW0(config-if-range)#
```

### Configure an access port
To set FastEthernet0/4 to use VLAN 120, run the following:
```IOS
SW0(config)#interface FastEthernet0/4
SW0(config-if)#switchport access vlan 120
```

### Configure a trunk port
To set up FastEthernet0/1 as a trunk port, run the following:
```IOS
SW0(config)#interface FastEthernet0/1
SW0(config-if)#switchport mode trunk
```

### Enable Routing on a Multi Layer Switch
```IOS
SW0(config)#ip routing
```