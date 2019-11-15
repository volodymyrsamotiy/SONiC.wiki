```Port``` class (```sonic-swss/orchagent/port.h```) should define the following private members:
```
class Port
{
public:
    sai_port_priority_flow_control_mode_t m_pfc_mode;
    uint8_t m_pfc_rx_bitmask;
    uint8_t m_pfc_tx_bitmask;
};
```

```PortsOrch``` class should implement listed below *public* APIs, which are intended to be used by other orchestration agents in order set/get PFC on the port. Also ```PortsOrch``` class should implement shown below *private* API in order to handle asymmetric PFC mode configuration.
```
class PortsOrch : public Orch, public Subject
{
public:
    bool setPortPfcRx(sai_object_id_t portId, uint8_t pfc_bitmask);
    bool getPortPfcRx(sai_object_id_t portId, uint8_t *pfc_bitmask);
    bool setPortPfcTx(sai_object_id_t portId, uint8_t pfc_bitmask);
    bool getPortPfcTx(sai_object_id_t portId, uint8_t *pfc_bitmask);
private:
    bool setPortPfcAsym(Port &port, string pfc_asym);
};
```

### Enable asymmetric PFC
* Get curren

### Disable asymmetric PFC