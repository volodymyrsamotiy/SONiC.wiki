# Overview

This document describes requirements and high level design for 40K VNET routes support in SONiC.
Proposed solution is based on already implemented BITMAP VNET feature.
So, the scope is mainly to describe only new changes, required to meet 40K scaling requirements.

# Requirements

The following scaling numbers should be supported
| Object Name    | Max Number     | Notes                      |
|----------------|----------------|----------------------------|
| VNET           | 512            | 32 local + 480 remote VNIs |
| VNET interface | 32             | One per local VNET         |
| VNET route     | 40000          | Local + tunnel routes      |
| VNET endpoint  | 4000           |                            |

# Design

## Create VNET

![](https://github.com/volodymyrsamotiy/SONiC/raw/vnet/images/vxlan_hld/vnet_bitmap_create.png)

### SAI APIs and Attributes

#### create_virtual_router

| ID                                      | Value                                                   |
|-----------------------------------------|---------------------------------------------------------|
| SAI_VIRTUAL_ROUTER_ATTR_SRC_MAC_ADDRESS | memcpy(attr.value.mac, mac.getMac(), sizeof(sai_mac_t)) |

#### create_bridge

| ID                   | Value              |
|----------------------|--------------------|
| SAI_BRIDGE_ATTR_TYPE | SAI_BRIDGE_TYPE_1D |

#### create_router_interface

| ID                                          | Value                                                            |
|---------------------------------------------|------------------------------------------------------------------|
| SAI_ROUTER_INTERFACE_ATTR_VIRTUAL_ROUTER_ID | gVirtualRouterId                                                 |
| SAI_ROUTER_INTERFACE_ATTR_SRC_MAC_ADDRESS   | memcpy(attr.value.mac, gMacAddress.getMac(), sizeof(sai_mac_t)); | 
| SAI_ROUTER_INTERFACE_ATTR_TYPE              | SAI_ROUTER_INTERFACE_TYPE_BRIDGE                                 |
| SAI_ROUTER_INTERFACE_ATTR_BRIDGE_ID         | info.bridge_id                                                   |
| SAI_ROUTER_INTERFACE_ATTR_MTU               | VNET_BITMAP_RIF_MTU                                              |

#### create_bridge_port

| ID                                     | Value                                     |
|----------------------------------------|-------------------------------------------|
| SAI_BRIDGE_PORT_ATTR_TYPE              | SAI_BRIDGE_PORT_TYPE_1D_ROUTER            |
| SAI_BRIDGE_PORT_ATTR_RIF_ID            | info.rif_id                               |
| SAI_BRIDGE_PORT_ATTR_BRIDGE_ID         | info.bridge_id                            |
| SAI_BRIDGE_PORT_ATTR_FDB_LEARNING_MODE | SAI_BRIDGE_PORT_FDB_LEARNING_MODE_DISABLE |

#### create_table_bitmap_classification_entry

| ID                                                         | Value                                                     |
|------------------------------------------------------------|-----------------------------------------------------------|
| SAI_TABLE_BITMAP_CLASSIFICATION_ENTRY_ATTR_ACTION          | SAI_TABLE_BITMAP_CLASSIFICATION_ENTRY_ACTION_SET_METADATA |
| SAI_TABLE_BITMAP_CLASSIFICATION_ENTRY_ATTR_IN_RIF_METADATA | vnet_id_                                                  |

#### Tunnel mapping for VRF to VNI (like bridge to VNI)

## Remove VNET

Remove flow is almost the same as for the current BITMAP VNET implementation, it is simple one and just removes SAI objects in reverse order to how they were created.

## Create VNET Interface

![](https://github.com/volodymyrsamotiy/SONiC/raw/vnet/images/vxlan_hld/vnet_bitmap_intf_create.png)

### SAI APIs and Attributes

#### create_router_interface

| ID                                           | Value                                                            |
|----------------------------------------------|------------------------------------------------------------------|
| SAI_ROUTER_INTERFACE_ATTR_VIRTUAL_ROUTER_ID  | vrf_id                                                           |
| SAI_ROUTER_INTERFACE_ATTR_SRC_MAC_ADDRESS    | memcpy(attr.value.mac, gMacAddress.getMac(), sizeof(sai_mac_t)); |
| SAI_ROUTER_INTERFACE_ATTR_TYPE               | SAI_ROUTER_INTERFACE_TYPE_VLAN                                   |
| SAI_ROUTER_INTERFACE_ATTR_VLAN_ID            | port.m_vlan_info.vlan_oid                                        |
| SAI_ROUTER_INTERFACE_ATTR_MTU                | port.m_mtu                                                       |

#### create_route_entry    /* IP2ME */

| ID                                 | Value                     |
|------------------------------------|---------------------------|
| SAI_ROUTE_ENTRY_ATTR_PACKET_ACTION | SAI_PACKET_ACTION_FORWARD |
| SAI_ROUTE_ENTRY_ATTR_NEXT_HOP_ID   | cpu_port.m_port_id        |

#### create_table_bitmap_router_entry

| ID                                 | Value                     |
|------------------------------------|---------------------------|
|                                    |                           |

## Remove VNET Interface

Remove flow is almost the same as for the current BITMAP VNET implementation, it is simple one and just removes SAI objects in reverse order to how they were created.

## Create Local VNET Route

![](https://github.com/volodymyrsamotiy/SONiC/raw/vnet/images/vxlan_hld/vnet_bitmap_local_route_create.png)

### SAI APIs and Attributes

#### create_table_bitmap_router_entry

subnet
| ID                                                  | Value                                         |
|-----------------------------------------------------|-----------------------------------------------|
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_ACTION           | SAI_TABLE_BITMAP_ROUTER_ENTRY_ACTION_TO_LOCAL |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_ROUTER_INTERFACE | port.m_rif_id                                 |

nexthop
| ID                                              | Value                                           |
|-------------------------------------------------|-------------------------------------------------|
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_ACTION       | SAI_TABLE_BITMAP_ROUTER_ENTRY_ACTION_TO_NEXTHOP |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_NEXT_HOP     | nh_id                                           |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_TUNNEL_INDEX | 0                                               |

| ID                                                     | Value            |
|--------------------------------------------------------|------------------|
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_PRIORITY            | routeInfo.offset |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_IN_RIF_METADATA_KEY | peerBitmap       |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_DST_IP_KEY          | pfx              |


#### If (peerBitmap has mor than 1 bit set) then need to set yet another attr (SAI team to define)

| ID                                 | Value                     |
|------------------------------------|---------------------------|
|                                    |                           |

## Remove Local VNET Route

Remove flow is almost the same as for the current BITMAP VNET implementation, it is simple one and just removes SAI objects in reverse order to how they were created.

## Create Tunnel VNET Route

![](https://github.com/volodymyrsamotiy/SONiC/raw/vnet/images/vxlan_hld/vnet_bitmap_local_route_create.png)

### SAI APIs and Attributes

#### create_fdb_entry

| ID                                | Value                     |
|-----------------------------------|---------------------------|
| SAI_FDB_ENTRY_ATTR_TYPE           | SAI_FDB_ENTRY_TYPE_STATIC |
| SAI_FDB_ENTRY_ATTR_BRIDGE_PORT_ID | bInfo.bridge_port_rif_id  |
| SAI_FDB_ENTRY_ATTR_PACKET_ACTION  | SAI_PACKET_ACTION_FORWARD |

#### create_next_hop

| ID                                    | Value                |
|---------------------------------------|----------------------|
| SAI_NEXT_HOP_ATTR_TYPE                | SAI_NEXT_HOP_TYPE_IP |
| SAI_NEXT_HOP_ATTR_IP                  | underlay_rif_addr    |
| SAI_NEXT_HOP_ATTR_ROUTER_INTERFACE_ID | underlay_rif_id      |

#### create_table_bitmap_router_entry

| ID                                                     | Value                                           |
|--------------------------------------------------------|-------------------------------------------------|
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_ACTION              | SAI_TABLE_BITMAP_ROUTER_ENTRY_ACTION_TO_NEXTHOP |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_PRIORITY            | tunnelRouteInfo.offset                          |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_IN_RIF_METADATA_KEY | peerBitmap                                      |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_DST_IP_KEY          | pfx                                             |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_NEXT_HOP            | tunnelRouteInfo.nexthopId                       |
| SAI_TABLE_BITMAP_ROUTER_ENTRY_ATTR_TUNNEL_INDEX        | tunnelIndex                                     |

## Remove Tunnel VNET Route

Remove flow is almost the same as for the current BITMAP VNET implementation, it is simple one and just removes SAI objects in reverse order to how they were created.
