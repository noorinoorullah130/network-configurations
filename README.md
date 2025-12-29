1.  Configuration of Two LANs with Router:
    Router> enable
    Router# configure terminal
    
    ! Interface to LAN A
    Router(config)# interface GigabitEthernet0/0
    Router(config-if)# ip address 192.168.1.1 255.255.255.0
    Router(config-if)# no shutdown
    Router(config-if)# exit
    
    ! Interface to LAN B
    Router(config)# interface GigabitEthernet0/1
    Router(config-if)# ip address 192.168.2.1 255.255.255.0
    Router(config-if)# no shutdown
    Router(config-if)# exit
    
    Router(config)# exit
    Router# write memory
    
    Now We can Ping each PC and will get Response

2.  In the Above one, we can Add a Server
    enable
    config terminal
    
    interface gigabitEthernet0/2
    ip address 192.168.3.1 255.255.255.0
    no shutdown
    exit
    
    end
    write

3.  DHCP on a router for your two LANs

    Step 1: Assign router interfaces
    
    enable
    configure terminal
    
    interface gigabitEthernet0/0
    ip address 192.168.1.1 255.255.255.0
    no shutdown
    exit
    
    interface gigabitEthernet0/1
    ip address 192.168.2.1 255.255.255.0
    no shutdown
    exit
    
    Step 2: Configure DHCP pools on the router
    
    ip dhcp pool LAN1
    network 192.168.1.0 255.255.255.0
    default-router 192.168.1.1
    dns-server 8.8.8.8
    exit
    
    ip dhcp pool LAN2
    network 192.168.2.0 255.255.255.0
    default-router 192.168.2.1
    dns-server 8.8.8.8
    exit
    
    Step 3: Exclude router IPs from DHCP pool
    
    ip dhcp excluded-address 192.168.1.1
    ip dhcp excluded-address 192.168.2.1
    
    Step 4: Connect PCs to switches
    
    PC0 & PC1 → Switch0
    PC2 & PC3 → Switch1
    Switch0 → Router G0/0
    Switch1 → Router G0/1
    Step 5: Set PCs to obtain IP automatically
    Click each PC → Desktop → IP Configuration → DHCP
    
    You should see:
    
    PC0 → 192.168.1.x (gateway 192.168.1.1)
    PC1 → 192.168.1.x
    PC2 → 192.168.2.x (gateway 192.168.2.1)
    PC3 → 192.168.2.x

4.  DHCP using a separate DHCP SERVER

    PART 1 — IP Configuration on Router Interfaces
    
    enable
    configure terminal
    
    interface g0/0
    ip address 192.168.1.1 255.255.255.0
    no shutdown
    exit
    
    interface g0/1
    ip address 192.168.2.1 255.255.255.0
    no shutdown
    exit
    
    PART 2 — Configure DHCP Server
    
    Click on the DHCP Server → Services → DHCP
    You will create 2 DHCP pools, one for each LAN.
    LAN1 (192.168.1.0/24)
    Fill the fields like this:
    
    Field	Value
    Pool Name	LAN1
    Default Gateway	192.168.1.1
    DNS Server	8.8.8.8
    Start IP Address	192.168.1.10
    Subnet Mask	255.255.255.0
    Maximum Number of Users	200
    Click Add.
    
    Purpose:
    DHCP server will assign IPs starting at 192.168.1.10
    Router is the default gateway
    DNS is Google
    LAN2 (192.168.2.0/24)
    
    Create second pool:
    
    Field	Value
    Pool Name	LAN2
    Default Gateway	192.168.2.1
    DNS Server	8.8.8.8
    Start IP Address	192.168.2.10
    Subnet Mask	255.255.255.0
    Maximum Number of Users	200
    Click Add.
    
    PART 3 — Router Must Forward DHCP Requests
    
    interface g0/0
    ip helper-address 192.168.1.X
    exit
    
    interface g0/1
    ip helper-address 192.168.1.X
    exit
    
    PART 4 — Configure DHCP Server’s Own IP
    
    Go to DHCP Server → Desktop → IP Configuration
    Set:
    
    IP Address: 192.168.1.5
    Subnet Mask: 255.255.255.0
    Default Gateway: 192.168.1.1
    DNS Server: 8.8.8.8
    
    Purpose:
    DHCP server must have a static IP inside LAN1
    
    PART 5 — Configure PCs
    
    On each PC:
    Desktop → IP Config → DHCP
    Done!
From LAN1 pool → 192.168.1.x

From LAN2 pool → 192.168.2.x
