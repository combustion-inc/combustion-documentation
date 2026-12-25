********************************************
MeatNet Node Bluetooth Low Energy (BLE) Spec
********************************************

:status: DRAFT

This document describes how Combustion Inc. MeatNet Nodes
(Kitchen Timer/Display, Charger/Repeater, etc.) send and receive data over BLE.

.. contents:: Table of Contents

Advertising
###########

When the Node is powered on, it continuously transmits advertising
packets.  The Node supports up to 4 simultaneous incoming BLE connections,
and up to 4 simultaneous outgoing BLE connections. If the Node
has less than 4 incoming BLE connections, it will transmit Connectable 
advertising packets, otherwise it will transmit Unconnectable advertising 
packets.

The Node's advertising interval is dependent on its mode of operation. While
at least one Probe connected to the MeatNet network is in Instant Read mode, 
the Node has an advertising interval of 100ms. Otherwise, the Node has an
advertising interval of 250ms.

.. _node_incoming_connections:

Incoming Connections
--------------------

A Node keeps one of its 4 incoming connections free for phones and apps: it
accepts at most 3 incoming connections from other MeatNet Nodes. While it holds
3, it sets the *No Room For Nodes* bit in its own device-info advertisement and
keeps transmitting Connectable advertising packets.

The bit is bit 2 (mask ``0x02``) of the preferences byte, beside *High Radio
Power*, in every Node product: Display Preferences, Booster Preferences, Gauge
Preferences and Engine Preferences. See each product's BLE specification for
where that byte sits in its advertisement.

* A Node does not connect to a Node advertising *No Room For Nodes*, whether or
  not the two are linked. The full Node can still connect to it, so a linked
  pair still links, in the other direction.
* Phones and apps ignore the bit.
* Only connections from Nodes count. A new incoming connection counts for its
  first 5 seconds, since it may be a Node that hasn't identified itself yet;
  after that it counts only if the Node on it has sent a
  `Heartbeat Message (0x49)`_ with a *Hop Count* of 0. Nodes send one every
  2 seconds; apps never do. This way Nodes that connect at the same time, as
  after a reboot, see the bit before any of them has identified itself.
* The Node clears the bit as soon as fewer than 3 incoming Node connections
  remain.
* A Node can still get in, for example one that started connecting before the
  bit was set. As soon as a fourth incoming connection identifies itself as a
  Node, the Node disconnects it. Connections from apps are never disconnected.
* Nodes on older firmware neither set nor honor the bit. One that connects to a
  Node that sets it, when that Node already has 3 incoming Node connections, is
  disconnected each time and reconnects until it is updated.

The format of the Advertising packet and scan response are shown in the
following tables.

BLE 4.0 Advertisement Packet
-------------------------------------

========================== ===== ==================================
Field                      Bytes Value
========================== ===== ==================================
Manufacturer Specific Data 24    See `Manufacturer Specific Data`_.
========================== ===== ==================================

.. _node_scan_response:

BLE 4.0 Scan Response
------------------------------

============ ===== ============================
Field        Bytes Value
============ ===== ============================
Service UUID 16    `Device Firmware Update Service`_ UUID
============ ===== ============================

Manufacturer Specific Data
--------------------------

.. _bluetooth company ids: https://www.bluetooth.com/specifications/assigned-numbers/company-identifiers/

The Node advertises the current state of all Combustion Inc. Probes connected
to its network.

It continually interleaves advertisements with the manufacturing data for
each of the probes on the repeater network, cycling through them one-by-one,
along with device-specific advertisements for the Node itself.

Repeated Probe Data
*******************

When advertising repeated Probe data, the Node uses the following format:

================================== ===== =========================================
Field                              Bytes Value
================================== ===== =========================================
Vendor ID                          2     ``0x09C7`` (see `Bluetooth company IDs`_)
Product Type                       1     See `Product Type`_.
Serial Number                      4     Probe serial number
Raw Temperature Data               13    See `Raw Temperature Data`_.
Mode/ID                            1     See `Mode and ID Data`_.
Battery Status and Virtual Sensors 1     See `Battery Status and Virtual Sensors`_.
Network Information                1     See `Network Information`_.
Overheating Sensors                1     Overheating sensors mask
================================== ===== =========================================

.. _node_gatt_services_and_characteristics:

GATT Services and Characteristics
#################################

The Node's connection interval is dependent on its mode of operation.  During
normal operation the probe expects a connection interval between 400ms and 500ms.
While in Instant Read mode, the Node updates its status more often and expects
a connection interval between 10ms and 30ms.

MeatNet Nodes implement the following GATT Services and Characteristics.

Device Information Service
--------------------------

This standard BLE service provides static information about the Node.
The UUID for the Device Information Service is ``0x181A``.

======================== ========== =================================== ==========
Characteristic           UUID       Description                         Properties
======================== ========== =================================== ==========
Manufacturer Name String ``0x2A29`` Manufacturer: “Combustion Inc”      Read
Model Number String      ``0x2A24`` Model: Device Specific (values TBD) Read
Serial Number String     ``0x2A25`` Device serial number                Read
Hardware Revision String ``0x2A27`` Hardware revision                   Read
Firmware Revision String ``0x2A26`` Firmware revision                   Read
======================== ========== =================================== ==========

UART Service
------------

The UART service is a custom BLE service that emulates a UART. The UUID for the
UART service is ``6E400001-B5A3-F393-E0A9-E50E24DCCA9E``.

The RX characteristic is used to receive data and the TX characteristic is used
to transmit data via BLE notifications. The format of the data sent and
received over this service is described in the `UART Messages`_ section.

============== ======================================== ========================================================= ===========
Characteristic UUID                                     Description                                                Properties
============== ======================================== ========================================================= ===========
RX             ``6E400002-B5A3-F393-E0A9-E50E24DCCA9E`` Peer device can send data to Node on RX characteristic.   Write
TX             ``6E400003-B5A3-F393-E0A9-E50E24DCCA9E`` Node can send data to a peer device on TX characteristic. Read/Notify
============== ======================================== ========================================================= ===========

Device Firmware Update Service
------------------------------

The Device Firmware Update (DFU) Service is a custom service provided by Nordic
service for updating the firmware on the Node.

Details TBD.


.. _node_uart_messages:

UART Messages
#############

The section describes the protocol that will be sent and received over the
Nordic UART Service.

Request Header
--------------

Each message will begin with the same 10 byte header, followed by the message
payload. The payload of each message type is described below.

============== ======== ===== ===================================================================
Value          Format   Bytes Description
============== ======== ===== ===================================================================
Sync Bytes     uint8_t  2     ``{ 0xCA, 0xFE }``
CRC            uint16_t 2     CRC of message type, request ID, payload length, and payload bytes.
                              CRC-16-CCITT (polynomial 0x1021) with 0xFFFF initial value.
Message type   uint8_t  1     Message type, leftmost bit is 0
Request ID     uint32_t 4     Random unique ID for this request, for repeater network propagation
Payload length uint8_t  1     Length of the message payload in bytes.
============== ======== ===== ===================================================================

Response Header
---------------

Each response message will include a 15 byte header with the following format.

============== ======== ===== ===================================================================
Value          Format   Bytes Description
============== ======== ===== ===================================================================
Sync Bytes     uint8_t  2     ``{ 0xCA, 0xFE }``
CRC            uint16_t 2     CRC of message type, request ID, response ID, success, payload length, and payload bytes.
                              CRC-16-CCITT (polynomial 0x1021) with 0xFFFF initial value.
Message type   uint8_t  1     Message type, leftmost bit is 1
Request ID     uint32_t 4     Original ID for the request that prompted this response
Response ID    uint32_t 4     Random unique ID for this response, for repeater network propagation.
Success        uint8_t  1     1 for success, 0 for failure
Payload length uint8_t  1     Length of the message payload in bytes.
============== ======== ===== ===================================================================

* Note that Responses have the leftmost bit of the 'Message type' field set to 1.


Messages
--------


Set Probe ID (``0x01``)
***********************

After receiving this message, the Node will propagate this message across
the MeatNet repeater network in order to get it to the Probe referenced by the
serial number in the message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Probe Serial Number   uint32_t 4     Probe serial number
New Probe ID          uint8_t  1     Probe identifier # (0-7)
===================== ======== ===== ========================

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.


Set Probe Color (``0x02``)
**************************

After receiving this message, the Node will propagate this message across
the MeatNet repeater network in order to get it to the Probe referenced by the
serial number in the message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Probe Serial Number   uint32_t 4     Probe serial number
New Probe Color       uint8_t  1     Probe color # (0-7)
===================== ======== ===== ========================

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.


Read Session Information (``0x03``)
***********************************

Gets session information for specified Probe on the MeatNet repeater network.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =====================================================
Value                 Format   Bytes Description
===================== ======== ===== =====================================================
Probe Serial Number   uint32_t 4     Probe serial number
===================== ======== ===== =====================================================

Response Payload
~~~~~~~~~~~~~~~~

====================== ======== ===== ==================================================
Value                  Format   Bytes Description
====================== ======== ===== ==================================================
Probe Serial Number    uint32_t 4     Probe serial number (0 = not present)
Probe Session ID       uint32_t 4     Random number that is genrated when Probe is removed from charger.
Probe Sample Period    uint16_t 2     Number of milliseconds between each log.
====================== ======== ===== ==================================================


Read Logs (``0x04``)
********************

After successfully receiving the request message, the Node responds
with a sequence of Read Log Response messages.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =======================
Value                 Format   Bytes Description
===================== ======== ===== =======================
Probe Serial Number   uint32_t 4     Probe serial number
Start Sequence number uint32_t 4     The first log requested
End Sequence number   uint32_t 4     The last log requested
===================== ======== ===== =======================

Response Payload
~~~~~~~~~~~~~~~~

========================= ======== ===== ==============================
Value                     Format   Bytes Description
========================= ======== ===== ==============================
Probe Serial Number       uint32_t 4     Probe serial number
Sequence number           uint32_t 4     Sequence number of the record.
Raw temperature data      uint8_t  13    See `raw temperature data`_.
Virtual sensors and state uint8_t  7     See `Prediction Log`_.
========================= ======== ===== ==============================


Set Prediction (``0x05``)
*************************

After receiving this message and successful response, the probe will enter the 
specified prediction mode with the specified set point temperature.  The probe 
will update the fields in the `Prediction Status`_ of its status characteristic.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
Set Prediction Data   uint16_t 2     See `Set Prediction Data`_
===================== ======== ===== =============================


Response Payload
~~~~~~~~~~~~~~~~

The Set Prediction Response message has no payload.


Read Over Tempearture (``0x06``)
********************************

After successfully receiving the request message, the Predictive Thermometer reads the 
value from flash and sends the response message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
===================== ======== ===== =============================


Response Payload
~~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
Over Temperature Flag uint8_t  1     1 if flag is set, otherwise 0
===================== ======== ===== =============================

Configure Food Safe (``0x07``)
******************************

Configures the Food Safety (USDA Safe) feature.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
Food Safe Data        uint8_t  10    See `Food Safe Data`_
===================== ======== ===== =============================

Response Payload
~~~~~~~~~~~~~~~~

The Configure Food Safe Response message has no payload.


Reset Food Safe (``0x08``)
**************************

Resets the Food Safe (USDA Safe) program's calculations. This will
clear the log reduction and seconds above threshold values, and reset the
prediction state to "Not Safe". It does not clear the Food Safe program
parameters, so potentially a Simplified program could immediately 
transition to 'Safe' if conditions are met (e.g. Core above 165 F).

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
===================== ======== ===== =============================

Response Payload
~~~~~~~~~~~~~~~~

The Reset Food Safe Response message has no payload.

Set Power Mode (``0x09``)
*************************

After receiving this message, the probe will update its power mode, which
determines whether the device will automatically power off in a charger or
remain on.

Request Payload
~~~~~~~~~~~~~~~

==================== ========= ===== =======================================
Value                Format    Bytes Description
==================== ========= ===== =======================================
Probe Serial Number  uint32_t  4     Probe serial number
Power Mode           uint8_t   1     See `Power Mode`_
==================== ========= ===== =======================================

Response Payload
~~~~~~~~~~~~~~~~

The Set Power Mode Response message has no payload.


Reset Thermometer (``0x0A``)
****************************

This causes the thermometer to reset itself, clearing its prediction and its data buffers and starting
a new cook session immediately.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
===================== ======== ===== =============================

Response Payload
~~~~~~~~~~~~~~~~

The Reset Thermometer Response message has no payload.

Set Probe High Low Alarm (``0x0B``)
***********************************

Configures high/low alarms on the Probe. Note that the ``Tripped`` bit is
ignored in each alarm's configuration, as it's read-only.

Request Payload
~~~~~~~~~~~~~~~

================================== ======== ===== =====================================================
Value                              Format   Bytes Description
================================== ======== ===== =====================================================
Probe Serial Number                uint32_t 4     Probe serial number
High Alarm Status array            uint16_t 22    High alarm status for each alarm (T1, T2, T3, T4, T5, T6, T7, T8, Core, Surface, Ambient). See `Alarm Status`_. ``Tripped`` is don't-care.
Low Alarm Status array             uint16_t 22    Low alarm status for each alarm (T1, T2, T3, T4, T5, T6, T7, T8, Core, Surface, Ambient). See `Alarm Status`_. ``Tripped`` is don't-care.
================================== ======== ===== =====================================================

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.

Silence Alarms (``0x0C``)
*************************

This command causes all alarms on this device, or on the entire repeater network,
to be silenced. Alarms triggered by overheat will not be silenced since that is
a critical event.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =========================================================
Value                 Format   Bytes Description
===================== ======== ===== =========================================================
Global                uint8_t  1     ``1`` for all Nodes/Probes, or ``0`` for only Node/Probe Serial Number
Product Type          uint8_t  1     See `Product Type`_
Probe Serial Number   uint32_t 4     Probe Serial number, if Global = ``0`` and product type is Probe
Node Serial Number    uint8_t  10    Serial number, if Global = ``0`` and product type is not Probe
===================== ======== ===== =========================================================

.. note::
   Only one of "Probe Serial Number" or "Node Serial Number" should be
   populated based on the product type.

Response Payload
~~~~~~~~~~~~~~~~

Responses will be generated by all Nodes that respond to this request.

===================== ======== ===== =========================================================
Value                 Format   Bytes Description
===================== ======== ===== =========================================================
Product Type          uint8_t  1     Type of device responding to the request. See `Product Type`_
Probe Serial Number   uint32_t 4     Probe Serial number
Node Serial Number    uint8_t  10    Serial number of device responding
===================== ======== ===== =========================================================

.. note::
   Only one of "Probe Serial Number" or "Node Serial Number" should be
   populated based on the product type.

Probe Debug Info (``0x0D``)
***************************

Reads diagnostic information from one Probe: how long it has been running, why
it last reset, how many times it has reset since power-on, the last fault it
recorded, and its battery voltage.

The request names the Probe by serial number. A Node connected directly to that
Probe asks it with the Probe's own Probe Debug Info message and sends the
answer, with the same Request ID, to its other connections; a Node that is not
connected to the Probe relays the request to its other connections. Every Node
connected to the Probe that receives the request asks it, so an App can receive
more than one response to a request; they carry the same Request ID and
different Response IDs.

Nodes running firmware without this message ignore it and do not relay it. A
Probe running firmware without it does not answer, so no response comes back.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Probe Serial Number   uint32_t 4     Serial number of the Probe to query
===================== ======== ===== ===============================================

Response Payload
~~~~~~~~~~~~~~~~

The Probe's serial number, followed by the Probe's own response payload
unchanged. Success is the Probe's.

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Probe Serial Number   uint32_t 4     Serial number of the Probe that answered
Uptime                uint32_t 4     Seconds since the Probe's current boot (not
                                     milliseconds as in Node Debug Info).
Reset Reason          uint32_t 4     As in Node Debug Info.
Boot Count            uint16_t 2     As in Node Debug Info.
Fault Boot            uint8_t  1     Boot Count of the fault's boot, modulo 256
                                     (one byte, where Node Debug Info has two).
Fault ID              uint32_t 4     0 if no fault has been recorded since
                                     power-on or a firmware update that changed
                                     the probe's memory layout (there is no
                                     Fault Valid field); otherwise as in Node
                                     Debug Info.
Fault PC              uint32_t 4     As in Node Debug Info.
Fault Info            uint32_t 4     As in Node Debug Info.
Battery Voltage       uint16_t 2     The Probe's battery voltage in millivolts. 0
                                     if not measured.
===================== ======== ===== ===============================================

See `Node Debug Info <node_debug_info_>`_ for the values these fields take.

Like a Node, a Probe resets itself in normal use, for example when it goes into
or comes out of a charger. The Probe BLE specification lists when, and its other
differences from a Node.

Device Connected (``0x40``)
***************************

Sent to notify other devices on the MeatNet Network that a device has connected
to the network.  There is no response for this message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =======================
Value                 Format   Bytes Description
===================== ======== ===== =======================
Product Type          uint8_t  1     See `Product Type`_
Probe Serial Number   uint32_t 4     Probe serial number, if applicable
Node Serial Number    uint8_t  10    Node serial number, if applicable
===================== ======== ===== =======================


Device Disconnected (``0x41``)
******************************

Sent to notify other devices on the MeatNet Network that a device has disconnected 
from the network. There is no response for this message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =======================
Value                 Format   Bytes Description
===================== ======== ===== =======================
Product Type          uint8_t  1     See `Product Type`_
Probe Serial Number   uint32_t 4     Probe serial number, if applicable
Node Serial Number    uint8_t  10    Node serial number, if applicable
===================== ======== ===== =======================


Read Node List (``0x42``)
*************************

Gets information about all Node devices on the MeatNet network.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =====================================================
Value                 Format   Bytes Description
===================== ======== ===== =====================================================
Page                  uint8_t  1     Page number to request (0 = first page, 1 = second)
===================== ======== ===== =====================================================

Response Payload
~~~~~~~~~~~~~~~~

====================== ======== ===== ==================================================
Value                  Format   Bytes Description
====================== ======== ===== ==================================================
Page                   uint8_t  1     Page number to request (0 = first page, 1 = second)
Total Pages            uint8_t  1     Total number of pages that can be requested
Node Count             uint8_t  1     Number of Nodes connected to the Network
Nodes on this Page     uint8_t  1     Number of Nodes on this page
Node 1 Device Number   uint8_t  1     Used to identify this Node in Topology list (Nodes start at 20)
Node 1 Product Type    uint8_t  1     Product Type of this Node
Node 1 Serial Number   uint8_t  10    Node Serial Number
Node 2 Device Number   uint8_t  1     Used to identify this Node in Topology list (Nodes start at 20)
Node 2 Product Type    uint8_t  1     Product Type of this Node
Node 2 Serial Number   uint8_t  10    Node Serial Number
Node 3 Device Number   uint8_t  1     Used to identify this Node in Topology list (Nodes start at 20)
Node 3 Product Type    uint8_t  1     Product Type of this Node
Node 3 Serial Number   uint8_t  10    Node Serial Number
Node 4 Device Number   uint8_t  1     Used to identify this Node in Topology list (Nodes start at 20)
Node 4 Product Type    uint8_t  1     Product Type of this Node
Node 4 Serial Number   uint8_t  10    Node Serial Number
Node 5 Device Number   uint8_t  1     Used to identify this Node in Topology list (Nodes start at 20)
Node 5 Product Type    uint8_t  1     Product Type of this Node
Node 5 Serial Number   uint8_t  10    Node Serial Number
====================== ======== ===== ==================================================


Read Network Topology (``0x43``)
********************************

Gets information about devices connected to a Node on the network.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =====================================================
Value                 Format   Bytes Description
===================== ======== ===== =====================================================
Node Serial Number    uint8_t  10    Node Serial Number to query
===================== ======== ===== =====================================================

Response Payload
~~~~~~~~~~~~~~~~

====================== ======== ===== ==================================================
Value                  Format   Bytes Description
====================== ======== ===== ==================================================
Node Device #          uint8_t  1     Node Device number queried (based on Node List response)
Node Product Type      uint8_t  1     Product Type of this Node
Node Serial Number     uint8_t  10    This Node's serial number, for confirmation
Inbound Conn. Count    uint8_t  1     Number of inbound connections to this Node
Inbound Device 1 ID    uint8_t  1     Device Number of Device (based on Probe List and Node List)
Inbound Device 1 RSSI  int8_t   1     RSSI signal strength of this connection
Inbound Device 2 ID    uint8_t  1     Device Number of Device (based on Probe List and Node List)
Inbound Device 2 RSSI  int8_t   1     RSSI signal strength of this connection
Inbound Device 3 ID    uint8_t  1     Device Number of Device (based on Probe List and Node List)
Inbound Device 3 RSSI  int8_t   1     RSSI signal strength of this connection
Inbound Device 4 ID    uint8_t  1     Device Number of Device (based on Probe List and Node List)
Inbound Device 4 RSSI  int8_t   1     RSSI signal strength of this connection
Outbound Conn. Count   uint8_t  1     Number of outbound connections from this Node
Outbound Device 1 ID   uint8_t  1     Device Number of Device (based on Probe List and Node List)
Outbound Device 1 RSSI int8_t   1     RSSI signal strength of this connection
Outbound Device 2 ID   uint8_t  1     Device Number of Device (based on Probe List and Node List)
Outbound Device 2 RSSI int8_t   1     RSSI signal strength of this connection
Outbound Device 3 ID   uint8_t  1     Device Number of Device (based on Probe List and Node List)
Outbound Device 3 RSSI int8_t   1     RSSI signal strength of this connection
Outbound Device 4 ID   uint8_t  1     Device Number of Device (based on Probe List and Node List)
Outbound Device 4 RSSI int8_t   1     RSSI signal strength of this connection
====================== ======== ===== ==================================================


Read Probe List (``0x44``)
********************************

Reads list of Probes on the MeatNet repeater network.

Request Payload
~~~~~~~~~~~~~~~

This request has no payload.

Response Payload
~~~~~~~~~~~~~~~~

====================== ======== ===== ========================================================
Value                  Format   Bytes Description
====================== ======== ===== ========================================================
Probe 1 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 1 Serial Number  uint32_t 4     Probe serial number
Probe 2 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 2 Serial Number  uint32_t 4     Probe serial number
Probe 3 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 3 Serial Number  uint32_t 4     Probe serial number
Probe 4 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 4 Serial Number  uint32_t 4     Probe serial number
Probe 5 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 5 Serial Number  uint32_t 4     Probe serial number
Probe 6 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 6 Serial Number  uint32_t 4     Probe serial number
Probe 7 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 7 Serial Number  uint32_t 4     Probe serial number
Probe 8 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 8 Serial Number  uint32_t 4     Probe serial number
Probe 9 Device Number  uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 9 Serial Number  uint32_t 4     Probe serial number
Probe 10 Device Number uint8_t  1     Device Number, used to index this Probe, shown on Nodes.
Probe 10 Serial Number uint32_t 4     Probe serial number
====================== ======== ===== ========================================================


Probe Status (``0x45``)
********************************

Sends notification with a Probe's status. There is no response for this message.

Request Payload
~~~~~~~~~~~~~~~

================================== ======== ===== ===========================================================================================
Value                              Format   Bytes Description
================================== ======== ===== ===========================================================================================
Probe Serial Number                uint32_t 4     Serial number of Probe for which this the following data pertains.
Log Range                          uint32_t 8     Range of logs available on the probe. Two ``uint32_t`` sequence numbers (``min``, ``max``).
Current Raw Temperature Data       uint8_t  13    See `Raw Temperature Data`_.
Mode/ID                            uint8_t  1     See `Mode and ID Data`_.
Battery Status and Virtual Sensors uint8_t  1     See `Battery Status and Virtual Sensors`_.
Prediction Status                  uint8_t  7     See `Prediction Status`_.
Food Safe Data                     uint8_t  10    See `Food Safe Data`_.    
Food Safe Status                   uint8_t  8     See `Food Safe Status`_.
Network Information                uint8_t  1     See `Network Information`_.
Overheating Sensors                uint8_t  1     See `Overheating Sensors`_.
Thermometer Preferences            uint8_t  1     See `Thermometer Preferences`_.
High Alarm Status Array            uint16_t 22    High alarm status for each alarm (T1, T2, T3, T4, T5, T6, T7, T8, Core, Surface, Ambient). See `Alarm Status`_.
Low Alarm Status Array             uint16_t 22    Low alarm status for each alarm (T1, T2, T3, T4, T5, T6, T7, T8, Core, Surface, Ambient). See `Alarm Status`_.
Session ID                         uint32_t 4     Random number that is generated when the Probe is removed from the charger. 0 if not supplied.
Sample Period                      uint16_t 2     Number of milliseconds between each log.
================================== ======== ===== ===========================================================================================

A Session ID of 0 means the field was not supplied, and must be treated as
normal rather than exceptional. The value is reserved: a Probe never reports 0 as
a real session ID. It occurs when the Probe's firmware predates
this field, when the status was derived from advertising, which carries no
session data, and when the status passed through a Node whose firmware predates
this field, which re-encodes the message without these two values.

The declared payload length is not a substitute for that check. A payload of 99
bytes does mean the fields are absent, because the Node that sent it predates
them. A payload of 105 bytes only means the sending Node understands the fields:
a Node relaying a Probe whose own firmware predates them re-encodes a full
105-byte payload carrying a Session ID of 0. Treat the value, not the length, as
the signal.


Probe Firmware Revision (``0x46``)
***********************************

Requests information from the Probe's firmware version in its Device Information service. 
The information will come back encoded in this UART message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
===================== ======== ===== =============================

Response Payload
~~~~~~~~~~~~~~~~

================================== ======== ===== ===========================================================================================
Value                              Format   Bytes Description
================================== ======== ===== ===========================================================================================
Probe Serial Number                uint32_t 4     Serial number of Probe for which this the following data pertains.
Firmware Revision String           uint8_t  20    Firmware revision
================================== ======== ===== ===========================================================================================


Probe Hardware Revision (``0x47``)
***********************************

Requests information from the Probe's hardware version in its Device Information service. 
The information will come back encoded in this UART message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
===================== ======== ===== =============================

Response Payload
~~~~~~~~~~~~~~~~

================================== ======== ===== ===========================================================================================
Value                              Format   Bytes Description
================================== ======== ===== ===========================================================================================
Probe Serial Number                uint32_t 4     Serial number of Probe for which this the following data pertains.
Hardware Revision String           uint8_t  16    Hardware revision
================================== ======== ===== ===========================================================================================


Probe Model Information (``0x48``)
***********************************

Requests information from the Probe's model information in its Device Information service. 
The information will come back encoded in this UART message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== =============================
Value                 Format   Bytes Description
===================== ======== ===== =============================
Probe Serial Number   uint32_t 4     Probe serial number
Model Number String   uint8_t  50    Model: Product model, SKU and lot number in string
===================== ======== ===== =============================


Heartbeat Message (``0x49``)
****************************

Message sent by each node indicating connection status to other devices in the MeatNet network.
Outbound and inbound messages are interleaved. It has no response.

Request Payload
~~~~~~~~~~~~~~~~

This message is comprised of a header followed by four connection detail records.

Header
""""""

======================= ======== ===== ===================================================================
Value                   Format   Bytes Description
======================= ======== ===== ===================================================================
Node Serial Number      uint8_t  10    This node's serial number.
MAC Address             uint8_t  6     This node's MAC address.
Product Type            uint8_t  1     This node's `Product Type`_
Hop Count               uint8_t  1     The number of hops this message has taken in the network.
Inbound/Outbound        uint8_t  1     Boolean set to true if the connections in this message are inbound.
======================= ======== ===== ===================================================================

The sending node sets *Hop Count* to 0, and each node that forwards the heartbeat adds 1. A node
ignores a heartbeat whose *Hop Count* is above 10 and doesn't forward one whose count would go
above 10, so a node with this behavior never relays a heartbeat past 10 hops. Nodes on older
firmware forward heartbeats without this limit.

Connection Detail Records
"""""""""""""""""""""""""

Probe and node serial numbers are constructed differently; if the *Product Type* field is a Probe,
the serial number will be encoded as a ``uint32_t`` located in the first 4 bytes of the
*Serial Number* field, with the remaining 6 bytes being unpopulated. If it's a node serial number,
it will be encoded as a 10-byte ``uint8_t`` array.

===================== ======== ===== ==================================================
Value                 Format   Bytes Description
===================== ======== ===== ==================================================
Serial Number         uint8_t  10    Serial number of the device connected to the Node.
Product Type          uint8_t  1     This device's `Product Type`_
Attributes            uint8_t  1     See `Attributes Field Definition`_.
RSSI                  int8_t   1     The RSSI of the connection to this device.
===================== ======== ===== ==================================================

Attributes Field Definition
"""""""""""""""""""""""""""

==== ==================================================
Bits Description
==== ==================================================
1    Set if this connection detail record is populated.
2-8  Reserved.
==== ==================================================


Associate Node (``0x4A``)
*************************

Requests one directly-connected Node to associate with the Node sending this message.
Neither Request nor Response have payload data. A 'success' Response will indicate the
Node receiving the message has associated with the Node sending the message (either newly
associated, or was previously associated).

Request payload
~~~~~~~~~~~~~~~

This request has no payload.

Response payload
~~~~~~~~~~~~~~~~

This response has no payload.


Sync Thermometer List (``0x4B``)
********************************

Message sent by each Node indicating which Therometers are assigned to the available positions in
MeatNet. Used for synchronizing this list across multiple Node devices.

Request Payload
~~~~~~~~~~~~~~~

This message contains information about which thermometer serial number is in each position in MeatNet's
data module.

=========================== ======== ===== ===================================================================
Value                       Format   Bytes Description
=========================== ======== ===== ===================================================================
MAC Address                 uint8_t  6     MAC address of the Node that sent this list.
Thermometer 1 data present  uint8_t  1     Boolean, true if thermometer data is present in this position.
Thermometer 1 serial number uint32_t 4     Thermometer serial number, if present.
Thermometer 2 data present  uint8_t  1     Boolean, true if thermometer data is present in this position.
Thermometer 2 serial number uint32_t 4     Thermometer serial number, if present.
Thermometer 3 data present  uint8_t  1     Boolean, true if thermometer data is present in this position.
Thermometer 3 serial number uint32_t 4     Thermometer serial number, if present.
Thermometer 4 data present  uint8_t  1     Boolean, true if thermometer data is present in this position.
Thermometer 4 serial number uint32_t 4     Thermometer serial number, if present.
=========================== ======== ===== ===================================================================

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.


Read Linked Devices (``0x73``)
******************************

Gets a paginated list of all devices that are linked to this Node. Start by requesting
page 0, then increment the page number until ``page == totalPages - 1``.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Page                  uint8_t  1     Page number (0-indexed)
===================== ======== ===== ========================

Response Payload
~~~~~~~~~~~~~~~~

Each page contains up to 4 linked device entries (18 bytes each).

=========================== ======== ===== ====================================================
Value                       Format   Bytes Description
=========================== ======== ===== ====================================================
Page                        uint8_t  1     Requested page number
Total Pages                 uint8_t  1     Total number of pages available
Total Count                 uint8_t  1     Total number of linked devices across all pages
Count On Page               uint8_t  1     Number of devices on this page (0-4)
Device 1 Product Type       uint8_t  1     See `Product Type`_
Device 1 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 1 Timestamp          uint32_t 4     Unix timestamp of when device was linked (0 if unavailable)
Device 1 Legacy             uint8_t  1     ``1`` = legacy v1 entry (MAC in first 6 bytes of Serial Number); ``0`` = resolved v2 entry
Device 2 Product Type       uint8_t  1     See `Product Type`_
Device 2 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 2 Timestamp          uint32_t 4     Unix timestamp of when device was linked (0 if unavailable)
Device 2 Legacy             uint8_t  1     ``1`` = legacy v1 entry (MAC in first 6 bytes of Serial Number); ``0`` = resolved v2 entry
Device 3 Product Type       uint8_t  1     See `Product Type`_
Device 3 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 3 Timestamp          uint32_t 4     Unix timestamp of when device was linked (0 if unavailable)
Device 3 Legacy             uint8_t  1     ``1`` = legacy v1 entry (MAC in first 6 bytes of Serial Number); ``0`` = resolved v2 entry
Device 4 Product Type       uint8_t  1     See `Product Type`_
Device 4 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 4 Timestamp          uint32_t 4     Unix timestamp of when device was linked (0 if unavailable)
Device 4 Legacy             uint8_t  1     ``1`` = legacy v1 entry (MAC in first 6 bytes of Serial Number); ``0`` = resolved v2 entry
=========================== ======== ===== ====================================================

Legacy entries are devices linked under the v1 (MAC-only) protocol that have
not yet been resolved to a v2 serial number. When ``Legacy`` is ``1`` the
first 6 bytes of the ``Serial Number`` field hold the device's BLE MAC
address and the remaining 6 bytes are ``0xFF`` padding; ``Timestamp`` is
``0``. Receivers should treat these entries as MAC-keyed and let their local
v1→v2 resolution path upgrade them when the device is next observed on-air.


Read Unlinked Devices (``0x74``)
********************************

Gets a paginated list of all devices that have been explicitly unlinked from this Node.
Uses the same request and response format as `Read Linked Devices (0x73)`_.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Page                  uint8_t  1     Page number (0-indexed)
===================== ======== ===== ========================

Response Payload
~~~~~~~~~~~~~~~~

Each page contains up to 4 unlinked device entries (18 bytes each). The per-entry
format matches `Read Linked Devices (0x73)`_; ``Legacy`` is always ``0`` for
unlinked entries (legacy state is only meaningful for the linked list).

=========================== ======== ===== ====================================================
Value                       Format   Bytes Description
=========================== ======== ===== ====================================================
Page                        uint8_t  1     Requested page number
Total Pages                 uint8_t  1     Total number of pages available
Total Count                 uint8_t  1     Total number of unlinked devices across all pages
Count On Page               uint8_t  1     Number of devices on this page (0-4)
Device 1 Product Type       uint8_t  1     See `Product Type`_
Device 1 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 1 Timestamp          uint32_t 4     Unix timestamp of when device was unlinked (0 if unavailable)
Device 1 Legacy             uint8_t  1     Always ``0`` for unlinked entries
Device 2 Product Type       uint8_t  1     See `Product Type`_
Device 2 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 2 Timestamp          uint32_t 4     Unix timestamp of when device was unlinked (0 if unavailable)
Device 2 Legacy             uint8_t  1     Always ``0`` for unlinked entries
Device 3 Product Type       uint8_t  1     See `Product Type`_
Device 3 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 3 Timestamp          uint32_t 4     Unix timestamp of when device was unlinked (0 if unavailable)
Device 3 Legacy             uint8_t  1     Always ``0`` for unlinked entries
Device 4 Product Type       uint8_t  1     See `Product Type`_
Device 4 Serial Number      uint8_t  12    Product serial number (see `Product Serial Number`_)
Device 4 Timestamp          uint32_t 4     Unix timestamp of when device was unlinked (0 if unavailable)
Device 4 Legacy             uint8_t  1     Always ``0`` for unlinked entries
=========================== ======== ===== ====================================================


Link Device (``0x75``)
**********************

Explicitly links a device by its serial number. After processing the request, the Node
broadcasts a `Device Linked (0x77)`_ notification to all other connected Nodes.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Product Type          uint8_t  1     See `Product Type`_
Serial Number         uint8_t  12    Product serial number (see `Product Serial Number`_)
Timestamp             uint32_t 4     Unix timestamp of link operation (0 if unavailable)
===================== ======== ===== ========================

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.


Unlink Device (``0x76``)
************************

Explicitly unlinks a device by its serial number. After processing the request, the Node
broadcasts a `Device Unlinked (0x78)`_ notification to all other connected Nodes.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Product Type          uint8_t  1     See `Product Type`_
Serial Number         uint8_t  12    Product serial number (see `Product Serial Number`_)
Timestamp             uint32_t 4     Unix timestamp of unlink operation (0 if unavailable)
===================== ======== ===== ========================

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.


Device Linked (``0x77``)
************************

Notification sent by a Node when a device has been linked. This message follows the same
fire-and-forget pattern as `Device Connected (0x40)`_. Other Nodes rebroadcast this
notification to synchronize link state across the network. There is no response for this
message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Product Type          uint8_t  1     See `Product Type`_
Serial Number         uint8_t  12    Product serial number (see `Product Serial Number`_)
Timestamp             uint32_t 4     Unix timestamp of when device was linked (0 if unavailable)
===================== ======== ===== ========================


Device Unlinked (``0x78``)
**************************

Notification sent by a Node when a device has been unlinked. This message follows the same
fire-and-forget pattern as `Device Connected (0x40)`_. Other Nodes rebroadcast this
notification to synchronize unlink state across the network. There is no response for this
message.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Product Type          uint8_t  1     See `Product Type`_
Serial Number         uint8_t  12    Product serial number (see `Product Serial Number`_)
Timestamp             uint32_t 4     Unix timestamp of when device was unlinked (0 if unavailable)
===================== ======== ===== ========================


Set Proximity Linking (``0x79``)
********************************

Enables or disables proximity-based auto-linking on this Node. When enabled, devices
within close proximity are automatically linked.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Enabled               uint8_t  1     1 to enable, 0 to disable
===================== ======== ===== ========================

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.


Read Proximity Linking (``0x7A``)
*********************************

Queries the current state of proximity-based auto-linking on this Node.

Request Payload
~~~~~~~~~~~~~~~

This request has no payload.

Response Payload
~~~~~~~~~~~~~~~~

===================== ======== ===== ========================
Value                 Format   Bytes Description
===================== ======== ===== ========================
Enabled               uint8_t  1     1 if enabled, 0 if disabled
===================== ======== ===== ========================


Sync Link Table (``0x7B``)
**************************

Trigger sent by a Node to ask the recipient to pull the sender's link and
unlink tables. The recipient acknowledges with a response of this same
opcode and then issues its own `Read Linked Devices (0x73)`_ and
`Read Unlinked Devices (0x74)`_ requests back to the sender, starting at
page ``0``. A recipient that supports `Link Table Digest (0x7D)`_ asks for
the sender's digest first and pulls only the lists that differ.

This trigger exists so that a Node whose link table has been reset can
recover from a peer that still holds the prior link state. Without it,
only the side that initiated the connection pulls the peer's tables, and
a peer with a wiped table would never re-learn the link on its own.

Request Payload
~~~~~~~~~~~~~~~

This request has no payload.

Response Payload
~~~~~~~~~~~~~~~~

This response has no payload.

Receiver Behavior
~~~~~~~~~~~~~~~~~

When merging entries received via `Read Linked Devices (0x73)`_ or
`Read Unlinked Devices (0x74)`_ — whether triggered by this message or by
the standard connection-establishment sync — a Node must never write its
own serial number into its local linked or unlinked table.

If a received entry's ``Serial Number`` matches the receiver's own serial
(and ``Product Type`` is ``Node``), the receiver must treat the entry as
if it referred to the **sending** peer's serial, and merge it on that
basis. If the sender's serial is not yet known to the receiver, the entry
must be dropped rather than written.

This substitution is what allows a reset Node to recover its link to a
peer: the peer's table contains the reset Node's own serial, and the
rewrite causes the reset Node to record the peer (not itself) as linked
or unlinked.


.. _node_debug_info:

Node Debug Info (``0x7C``)
**************************

Reads diagnostic information from one Node: how long it has been running, why
it last reset, how many times it has reset since power-on, the last fault it
recorded, and its battery voltage.

The request names the target Node by serial number. A Node that is not the
target relays the request to its other Node connections, and the target's
response is relayed back the same way, so an App connected to any Node can
query every Node on the network. The target remembers the last four Request IDs
it answered and answers each of them once, even if the request reaches it by
more than one path. Use a new Request ID for each query.

Nodes running firmware without this message ignore it and do not relay it.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Node Serial Number    uint8_t  10    Serial number of the Node to query, in ASCII
===================== ======== ===== ===============================================

Response Payload
~~~~~~~~~~~~~~~~

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Node Serial Number    uint8_t  10    Serial number of the responding Node, in ASCII
Uptime                uint64_t 8     Milliseconds since this boot. The Node's tick
                                     interval rounds slightly long, so Uptime runs
                                     about 0.1% slow.
Reset Reason          uint32_t 4     Why this boot happened: the nRF52 ``RESETREAS``
                                     register as read at boot. See below.
Boot Count            uint16_t 2     Resets since the last power-on. 0 for the
                                     power-on boot itself.
Fault Valid           uint8_t  1     1 if the fault fields hold a fault, 0 if none
                                     has been recorded since power-on.
Fault Boot            uint16_t 2     Boot Count of the boot in which the fault
                                     happened.
Fault ID              uint32_t 4     Kind of fault. See below.
Fault PC              uint32_t 4     Where the fault happened. See below.
Fault Info            uint32_t 4     Further detail. See below.
Battery Voltage       uint16_t 2     Battery voltage in millivolts. 0 if the Node
                                     can't measure it or hasn't measured it since
                                     this boot. See below.
===================== ======== ===== ===============================================

Firmware from before Battery Voltage was added sends a payload 2 bytes shorter;
read the missing field as 0.

Reset Reason is 0 after a power-on or brownout. Otherwise it is a combination
of these bits:

========== ========= ==================================================
Bit        Name      Reset source
========== ========= ==================================================
0x00000001 RESETPIN  Reset pin, including an external watchdog on Nodes with one
0x00000002 DOG       Watchdog
0x00000004 SREQ      Software request: after a firmware update, a fault, or a
                     restart in normal use (see below)
0x00000008 LOCKUP    CPU lockup
0x00010000 OFF       Wake from System OFF by a GPIO
0x00020000 LPCOMP    Wake from System OFF by the low-power comparator
0x00040000 DIF       Wake from System OFF by the debug interface
0x00080000 NFC       Wake from System OFF by an NFC field
0x00100000 VBUS      Wake from System OFF by VBUS rising
========== ========= ==================================================

Fault ID is one of:

========== ================== ==========================================================
Fault ID   Name               Fault PC and Fault Info
========== ================== ==========================================================
0x00000001 SoftDevice assert  PC of the assertion inside the SoftDevice. Info is 0.
0x00001001 Memory access      PC of the faulting instruction. Info as defined by the
                              SoftDevice for ``NRF_FAULT_ID_APP_MEMACC``.
0x00004001 SDK error          PC of the failed error check in debug builds, 0 in release
                              builds. Info is the error code, or 0xDEADBEEF for an SDK
                              assert (see 0x00004002).
0x00004002 SDK assert         Not produced by current firmware: SDK asserts are enabled
                              only in debug builds and are reported as 0x00004001.
0x00005001 Framework assert   PC holds the address of the module name in the firmware
                              image. Info is the location within that module.
0x00005002 Watchdog           The watchdog expired with no other fault recorded in that
                              boot. PC and Info are 0. Not every watchdog reset is
                              recorded: some hangs block the watchdog interrupt, and on
                              Nodes with an external watchdog that one can reset the
                              Node first (Reset Reason RESETPIN).
0x00005003 Hard fault         PC of the faulting instruction, or a later one for an
                              imprecise bus fault; 0 if the stack had overflowed. Info
                              is the CPU's Configurable Fault Status Register (CFSR).
========== ================== ==========================================================

The fault fields keep the most recent fault since power-on. Only the first
fault of a boot is kept, because later ones usually follow from it. They
survive every kind of reset except power-on and brownout, which clear them and
reset Boot Count to 0. A firmware update that changes the Node's memory layout
also clears them: the new firmware starts again at Boot Count 0. An update that
keeps the layout keeps them, so a fault from before the update still shows, and
its Fault PC refers to the earlier firmware.

Nodes reset themselves in normal use, so a higher Boot Count, or a Reset Reason
of ``SREQ``, does not by itself mean something went wrong:

* A Display resets when it is switched on after being switched off or timing
  out.
* A Booster resets when a probe is put in to charge, and again when it is taken
  out, so each charge adds 2 to Boot Count. It also resets when it is switched
  on after being switched off.
* An Engine resets when its dial is turned, or its USB power changes, while it
  is off.
* A Gauge normally switches its own power off, so switching it on again is a
  power-on.

A Node that restarts after a hard fault also reports ``SREQ``. To tell the two
apart, use the fault fields: the previous boot ended in a fault if Fault Valid is
1 and Fault Boot is one less than Boot Count.

Battery Voltage is the reading each Node already uses for its battery level:

=========== ============================================================================
Node        Battery Voltage
=========== ============================================================================
Gauge       Coin-cell voltage, filtered (a moving average of about four readings),
            measured about once a minute.
Booster     Battery voltage, measured every 5 seconds.
Display     Battery voltage, measured every 5 seconds. It holds its last value while an
            alarm sounds and while the battery is critically low.
Engine      Battery pack voltage, measured every 60 seconds. A failed read gives 0.
=========== ============================================================================


Link Table Digest (``0x7D``)
****************************

Asks a Node for a digest of its linked and unlinked lists, so the sender can
tell which of its own lists differ before pulling any pages. A Node sends it
to a peer when a link-table sync starts, and then pulls with
`Read Unlinked Devices (0x74)`_ and `Read Linked Devices (0x73)`_ only the
lists whose digest or count differs from its own, unlinked list first. If
both match, it pulls nothing.

Nodes running firmware without this message ignore it. The sender asks up to
three times, 2 seconds apart; if no response arrives within 6 seconds of the
first request, it pulls both lists.

This message is sent directly from Node to Node and is not relayed.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Node Serial Number    uint8_t  10    Serial number of the requesting Node, in ASCII
===================== ======== ===== ===============================================

Response Payload
~~~~~~~~~~~~~~~~

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Node Serial Number    uint8_t  10    Serial number of the responding Node, in ASCII
Linked Digest         uint64_t 8     Digest of the linked list. See below.
Unlinked Digest       uint64_t 8     Digest of the unlinked list. See below.
Linked Count          uint8_t  1     Devices covered by Linked Digest
Unlinked Count        uint8_t  1     Devices covered by Unlinked Digest
===================== ======== ===== ===============================================

Digest
~~~~~~

Each digest is a 64-bit FNV-1a hash (offset basis ``0xCBF29CE484222325``,
prime ``0x100000001B3``) of the devices in one list, as that list is served
by `Read Linked Devices (0x73)`_ or `Read Unlinked Devices (0x74)`_. Each
device is hashed once, even if the list holds more than one entry for it.
Both Nodes compute it from their own side of the pair: the responder with
the requester's serial from the request, the requester with the responder's
serial from the response. The bytes hashed are, in order:

#. For each device whose ``Product Type`` is not Probe, in ascending order of
   its 10 serial bytes compared as unsigned bytes: ``0x01``, then the 10
   serial bytes.
#. For each Probe, in ascending order of serial number: ``0x02``, then the
   4-byte serial number, little-endian.
#. ``0x03``, if the list holds the other Node of the pair.

The other Node of the pair adds only the ``0x03`` marker, because each
side's entry names the other. These are left out entirely: an entry naming
the computing Node itself, legacy entries (``Legacy`` = ``1``), and every
entry's product type and timestamp. A merge never changes these for a device
whose state already agrees, so two Nodes whose lists hold the same devices
compute the same digest, in whatever order their entries are stored.

The counts cover the devices hashed in steps 1 and 2. A list is pulled if
either its digest or its count differs.

For example, an empty list hashes to ``0xCBF29CE484222325``, and a list
holding only the Node ``ABCDEFGHIJ`` hashes to ``0x74F679ED396374B7`` with a
count of 1.


Clear All Links (``0x7E``)
**************************

.. warning::
   This message is destructive. Every Node it reaches erases its entire link
   table — every linked and unlinked device — and then disconnects from the
   other Nodes. It reaches every Node on the network, including Nodes in a
   neighboring home whose network has joined this one. There is no undo:
   devices link again only by proximity linking, or one at a time with
   `Link Device (0x75)`_. Confirm with the user before sending it, and ask
   them to switch on every device they want cleared first.

Starts every Node's link table over, for example when a table is corrupt or
full. An App connected to any Node may send it; Nodes never originate it.

The request carries a fixed confirmation code: the ASCII text
``CLEAR ALL LINKS``, 15 bytes, without a terminator. A Node ignores a request
whose payload is not exactly those 15 bytes, and does not relay it. The code
keeps a corrupted message, or a fault in another command, from being taken for
this one; it is not a password.

A Node that receives a request with the code:

#. Ignores it if it has already seen the Request ID, as for any relayed
   message. Use a new Request ID for each clear.
#. Relays it to all its other connections first, so it still reaches the Nodes
   beyond.
#. Erases its whole link table, linked and unlinked entries alike. An Engine
   also clears its control device, so it doesn't link it again at its next boot.
   It clears it as soon as it queues the erase, whatever the erase's result.
#. Sends a response carrying its own serial number once the erase has
   finished. The response is relayed back across the network like other Node
   responses, so the App receives one response from every Node the request
   reached. Success is ``1`` if the Node erased its table, and ``0`` if the
   erase could not start, failed, or did not finish within 5 seconds. A Node
   whose erase could not start or failed keeps its links and its connections.
   A Node whose erase did not finish within 5 seconds may still finish it
   later, with no second response and no disconnect, so its links are unknown.
   An Engine that answers ``0`` may also have lost its control device. Whatever
   the reason, send the clear again, with a new Request ID, until the Node
   answers ``1``.
#. About 15 seconds after a successful erase, disconnects all its connections
   to other Nodes, incoming and outgoing. Connections from Apps stay up, and so
   do connections to Probes. A Node counts an incoming connection as an App
   until a `Heartbeat Message (0x49)`_ with a *Hop Count* of 0 arrives on it.

Collect responses for 10 seconds after sending the request. A Node answers
within about 5 seconds and disconnects from the other Nodes about 15 seconds
after a successful erase, so responses relayed through it arrive within that
window; responses after it may never arrive. Wait for one clear's responses
before sending another: a Node that receives a second clear while it is still
erasing for the first answers only the second.

After the disconnect no Node holds any links, so Nodes connect to each other
again only by proximity linking. Nodes out of proximity range of each other
link again in separate groups, which do not merge by themselves, since a Node
syncs links only with Nodes it is linked to. Some Nodes also switch themselves
off two to three minutes, depending on the product, after they last received
Probe data, so a Node with no Probe linked may switch off before it links
again. After a clear, guide the user to wake their devices and link any that do
not reconnect with `Link Device (0x75)`_.

Nodes that miss the clear
~~~~~~~~~~~~~~~~~~~~~~~~~

The clear carries no timestamp or generation number. A Node that misses it —
because it is switched off, out of range, or runs firmware without this
message — keeps its link table. Firmware without this message also does not
relay it, so Nodes reachable only through such a Node miss it too. The next
time a Node that missed the clear connects to one that cleared, the link-table
sync (`Sync Link Table (0x7B)`_) copies its links back into the cleared Node,
and from there they spread again. So can a link-table response or
`Device Linked (0x77)`_ message that was already on its way when a Node
cleared. Compare the Nodes that responded with the Nodes the user expects, and
send the clear again once the missing ones are switched on and in range.

Request Payload
~~~~~~~~~~~~~~~

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Confirmation Code     uint8_t  15    ASCII ``CLEAR ALL LINKS``
                                     (``43 4C 45 41 52 20 41 4C 4C 20 4C 49 4E 4B 53``),
                                     no terminator
===================== ======== ===== ===============================================

For example, the complete request with Request ID ``0x7E000001`` is::

    CA FE BD A4 7E 01 00 00 7E 0F 43 4C 45 41 52 20 41 4C 4C 20 4C 49 4E 4B 53

Response Payload
~~~~~~~~~~~~~~~~

===================== ======== ===== ===============================================
Value                 Format   Bytes Description
===================== ======== ===== ===============================================
Node Serial Number    uint8_t  10    Serial number of the responding Node, in ASCII
===================== ======== ===== ===============================================


.. _product_serial_number:

Product Serial Number
---------------------

The product serial number is a 12-byte field. Its size comes from a C ``union``
of a 10-byte ``NodeSerialNumber`` and a 4-byte ``uint32_t`` probe serial number;
the ``uint32_t`` member forces 4-byte alignment on the union, adding 2 bytes of
trailing padding. Its interpretation depends on the product type:

* **Predictive Probe** (Product Type ``1``): 4-byte ``uint32_t`` probe serial number in bytes 0-3, with bytes 4-11 as padding (firmware sets these to ``0xFF``).
* **All other products**: 10-byte alphanumeric serial number (``uint8_t[10]``) in bytes 0-9, with bytes 10-11 as alignment padding.


Common Data Formats
###################

This document defines several data formats that are common between advertising
data and characteristic data.

.. _meatnet_product_type:

Product Type
------------

The product type is an enumerated value in an 8-bit (1-byte) field and gives
direction how to interpret the rest of the data in this message. Note that some
devices interleave messages with different 'Product Type' values.

Possible values:

* ``0``: Unknown
* ``1``: Predictive Probe
* ``2``: MeatNet Repeater Node (used in Advertisements to show repeated data)
* ``3``: Giant Grill Gauge
* ``4``: Display (Timer)
* ``5``: Booster (Charger)
* ``6``: Engine

.. _meatnet_product_serial_number:

Product Serial Number
---------------------

This 12-byte field contains a representation of the product serial number. This field is
a ``union`` of a ``uint32_t`` Probe serial number (first 4 bytes, bytes 4-11 padded) and
a ``char[10]`` alphanumeric Node serial number (bytes 0-9, bytes 10-11 are alignment
padding). The ``uint32_t`` member forces 4-byte alignment on the union, giving it a
12-byte size. Any time this field is present, the appropriate `Product Type`_ must also
be present so it can be decoded correctly.

Raw Temperature Data
--------------------

Raw temperature data is expressed in a packed 104-bit (13-byte) field:

====== ========================
Bits   Description
====== ========================
1-13   Thermistor 1 raw reading
14-26  Thermistor 2 raw reading
27-39  Thermistor 3 raw reading
40-52  Thermistor 4 raw reading
53-65  Thermistor 5 raw reading
66-78  Thermistor 6 raw reading
79-91  Thermistor 7 raw reading
92-104 Thermistor 8 raw reading
====== ========================

The range for each thermistor is -20°C - 369°C. Temperature is represented in
steps of 0.05°C::

    Temperature = (raw value * 0.05) - 20

Note: If the message's `Mode and ID Data`_ Mode field is Normal, this field will 
contain all 8 sensors' raw readings. If the Mode field is Instant Read, the
"Thermistor 1 raw reading" field will contain the Instant Read temperature, and
the other sensors will have a value of 0.

Mode and ID Data
----------------

Mode and ID data are expressed in a packed 8-bit (1-byte) field:

+------+--------------------------------+
| Bits | Description                    |
+======+================================+
|| 1-2 || Mode:                         |
||     || * ``0``: Normal               |
||     || * ``1``: Instant Read         |
||     || * ``2``: Reserved             |
||     || * ``3``: Error                |
+------+--------------------------------+
|| 3-5 || Color ID (8 total):           |
||     || * ``0``: Yellow               |
||     || * ``1``: Grey                 |
||     || * ``2``-``7``: TBD            |
+------+--------------------------------+
|| 6-8 || Probe identifier # (IDs 1-8): |
||     || * ``0``: ID 1                 |
||     || * ``1``: ID 2                 |
||     || * etc.                        |
+------+--------------------------------+

Virtual Sensors
---------------

Virtual sensors are expressed in a packed 5-bit field.

+------+----------------------------+
| Bits | Description                |
+======+============================+
|| 1-3 || `Virtual Core Sensor`_    |
||     || 3 bit enumeration         |
+------+----------------------------+
|| 4-5 || `Virtual Surface Sensor`_ |
||     || 2 bit enumeration         |
+------+----------------------------+
|| 6-7 || `Virtual Ambient Sensor`_ |
||     || 2 bit enumeration         |
+------+----------------------------+

Virtual Core Sensor 
*******************

Identifies the sensor that the Probe has determined is the "core" of the food.

- ``0``: T1 Sensor (tip)    
- ``1``: T2 Sensor
- ``2``: T3 Sensor
- ``3``: T4 Sensor
- ``4``: T5 Sensor
- ``5``: T6 Sensor

Virtual Surface Sensor 
**********************
- ``0``: T4 Sensor
- ``1``: T5 Sensor
- ``2``: T6 Sensor
- ``3``: T7 Sensor

Identifies the sensor that the Probe has determined is the "surface" of the food.

Virtual Ambient Sensor 
**********************
- ``0``: T5 Sensor
- ``1``: T6 Sensor
- ``2``: T7 Sensor
- ``3``: T8 Sensor

Identifies the sensor that the Probe has determined measures the ambient temperature around the food.

Battery Status and Virtual Sensors
----------------------------------

The device status is expressed in a packed 8-bit (1-byte) field:

+------+-----------------------+
| Bits | Description           |
+======+=======================+
|| 1   || Battery Status:      |
||     || * ``0``: Battery OK  |
||     || * ``1``: Low battery |
+------+-----------------------+
|| 2-8 || `Virtual Sensors`_   |
||     || 5 bit field          |
+------+-----------------------+

Virtual Sensors and State Log
------------------------------

The virtual sensors and prediction state log are expressed as a 16-bit (2-byte) field.

+--------+--------------------------------------+
| Bits   | Description                          |
+========+======================================+
|| 1-7   || `Virtual Sensors`_                  |
||       || 7 bit field                         |
+--------+--------------------------------------+
|| 8-11  || `Prediction State`_                 |
||       || 4 bit enumeration                   |
+--------+--------------------------------------+
|| 12-16 || Reserved                            |
+--------+--------------------------------------+

Overheating Sensors
-------------------

Overheating sensors are expressed in a packed 8-bit (1-byte) field. The MSB is T8, LSB is T1:

+------+--------------------------------------+
| Bits | Description                          |
+======+======================================+
|| 1   || T8 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+
|| 2   || T7 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+
|| 3   || T6 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+
|| 4   || T5 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+
|| 5   || T4 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+
|| 6   || T3 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+
|| 7   || T2 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+
|| 8   || T1 Status:                          |
||     || * ``0``: OK                         |
||     || * ``1``: Overheating                |
+------+--------------------------------------+

Thermometer Preferences
-----------------------

Thermometer preferences are expressed in a packed 8-bit (1-byte) field:

+------+---------------------------+
| Bits | Description               |
+======+===========================+
| 1-2  | See `Power Mode`_         |
+------+---------------------------+
| 3    | See `High Radio Power`_   |
+------+---------------------------+
| 4-8  | Reserved                  |
+------+---------------------------+

Power Mode
**********

Power Mode is expressed as a 2-bit enumerated field.

+------+--------------------------------+
| Bits | Description                    |
+======+================================+
|| 1-2 || Power mode:                   |
||     || * ``0``: Normal               |
||     || * ``1``: Always On            |
||     || * ``2-3``: Reserved           |
+------+--------------------------------+

High Radio Power
****************

High Radio Power is expressed as a 1-bit boolean field that indicates whether the device transmits at high radio power (+8 dBm) or normal power (+0 dBm).

+------+--------------------------------------------------+
| Bit  | Description                                      |
+======+==================================================+
|| 3   || High Radio Power:                               |
||     || * ``0``: Normal power (+0 dBm)                  |
||     || * ``1``: High power (+8 dBm)                    |
+------+--------------------------------------------------+

**Note:** MeatNet Node devices (Display, Booster, Gauge, Engine) transmit at high power (+8 dBm, bit=1) for improved range and MeatNet mesh reliability. When Nodes forward Probe status via MeatNet, they preserve the original Probe's high radio power bit value.

**RSSI Adjustment:** When using RSSI for proximity detection or MeatNet association, applications should adjust thresholds based on this bit. High power devices (+8 dBm) will show approximately 8 dB higher (less negative) RSSI values at the same physical distance compared to normal power devices.

Prediction Log
------------------------------

The Prediction Log is expressed as a 56-bit (7-byte) field.

+--------+--------------------------------------+
| Bits   | Description                          |
+========+======================================+
|| 1-7   || `Virtual Sensors`_                  |
||       || 7 bit field                         |
+--------+--------------------------------------+
|| 8-11  || `Prediction State`_                 |
||       || 4 bit enumeration                   |
+--------+--------------------------------------+
|| 12-13 || `Prediction Mode`_                  |
||       || 2 bit enumeration                   |
+--------+--------------------------------------+
|| 14-15 || `Prediction Type`_                  |
||       || 2 bit enumeration                   |
+--------+--------------------------------------+
|| 16-25 || `Prediction Set Point Temperature`_ |
||       || 10 bit field (0 to 1023)            |
+--------+--------------------------------------+
|| 26-42 || `Prediction Value Seconds`_         |
||       || 17 bit field (0 - 131071)           |
+--------+--------------------------------------+
|| 43-53 || `Estimated Core Temperature`_       |
||       || 11 bit field (0 - 1023)             |
+--------+--------------------------------------+
| 54-56  | Reserved                             |
+--------+--------------------------------------+


Prediction Status
-----------------

The prediction status is expressed in a packed 56-bit (7-byte) field:

+--------+--------------------------------------+
| Bits   | Description                          |
+========+======================================+
|| 1-4   || `Prediction State`_                 |
||       || 4 bit enumeration                   |
+--------+--------------------------------------+
|| 5-6   || `Prediction Mode`_                  |
||       || 2 bit enumeration                   |
+--------+--------------------------------------+
|| 7-8   || `Prediction Type`_                  |
||       || 2 bit enumeration                   |
+--------+--------------------------------------+
|| 9-18  || `Prediction Set Point Temperature`_ |
||       || 10 bit field (0 to 1023)            |
+--------+--------------------------------------+
|| 19-28 || `Heat Start Temperature`_           |
||       || 10 bit field (0 - 1023)             |
+--------+--------------------------------------+
|| 29-45 || `Prediction Value Seconds`_         |
||       || 17 bit field (0 - 131071)           |
+--------+--------------------------------------+
|| 46-56 || `Estimated Core Temperature`_       |
||       || 11 bit field (0 - 1023)             |
+--------+--------------------------------------+

.. _node_network_information:

Network Information
-------------------

+--------+----------------------+
| Bits   | Description          |
+========+======================+
|| 1-2   || `Hop Count`_        |
||       || * ``0``: 1 hop      |
||       || * ``1``: 2 hops     |
||       || * ``2``: 3 hops     |
||       || * ``3``: 4 hops     | 
+--------+----------------------+
|| 3-8   || Reserved            |
+--------+----------------------+

Hop Count
*********

The number of Repeater Network hops from the Probe for which this data pertains.


Set Prediction Data
-------------------

The set prediction data is expressed in a packed 16-bit (2-byte) field:

+--------+--------------------------------------+
| Bits   | Description                          |
+========+======================================+
|| 1-10  || `Prediction Set Point Temperature`_ |
||       || 10 bit field (0 to 1023)            |
+--------+--------------------------------------+
|| 11-12 || `Prediction Mode`_                  |
||       || 2 bit enumeration                   |
+--------+--------------------------------------+

Prediction Data Types
---------------------

Prediction State 
****************

The prediction state is expressed as a 4-bit enumerated field.

+------+-----------------------------------+
| Bits | Description                       |
+======+===================================+
|| 1-4 || Prediction State:                |
||     || * ``0``: Probe Not Inserted      |
||     || * ``1``: Probe Inserted          |
||     || * ``2``: Warming                 |
||     || * ``3``: Predicting              |
||     || * ``4``: Removal Prediction Done |
||     || * ``5``: Reserved State 5        |
||     || * ``6``: Reserved State 6        |
||     || ...                              |
||     || * ``14``: Reserved State 14      |
||     || * ``15``: Unknown                |
+------+-----------------------------------+

Prediction Mode 
***************

2 bit enumeration, enumerating the input mode of prediction.

- ``0``: None                     
- ``1``: Time to Removal         
- ``2``: Removal and Resting      
- ``3``: Reserved                 

Prediction Type
***************

2 bit enumeration, enumerating the type of prediction provided in the "Prediction Value Seconds" field.

- ``0``: None 
- ``1``: Removal 
- ``2``: Resting 
- ``3``: Reserved 

Prediction Set Point Temperature 
********************************

10-bit value.  Input set point of the prediction from 0 to 1023 in units of 1/10 degree Celsius::

    Prediction Set Point = (raw value * 0.1 C).

Heat Start Temperature
**********************

10-bit value.  The measured core temperature at heat start from 0 to 1023 in units of 1/10 degree Celsius:: 

    Heat Start Temperature = (raw value * 0.1 C)
    
Additionally::

    Percentage to Removal = Virtual Core Temperature / (Prediction Set Point - Heat Start Temperature)

Prediction Value Seconds
************************

17 bit value.  The current value of the prediction in seconds from now.

Estimated Core Temperature 
**************************

11-bit value.  The estimated current core temperature from -200 to 1847 in units of 1/10 degree Celsius::

    Core Temperature = (raw value * 0.1 C) - 20 C.


Food Safe Data
--------------

Configuration parameters for the Food Safe (USDA Safe) feature, in a packed 10-byte field.

+--------+-------------------------------------------+
| Bits   | Description                               |
+========+===========================================+
|| 1-3   || `Food Safe Mode`_                        |
||       || 3 bit enumeration                        |
+--------+-------------------------------------------+
|| 4-13  || `Product`_                               |
||       || 10 bit enumeration                       |
+--------+-------------------------------------------+
|| 14-16 || `Serving`_                               |
||       || 3 bit enumeration                        |
+--------+-------------------------------------------+
|| 17-29 || Selected threshold reference temperature |
||       || 13 bit encoded decimal                   |
+--------+-------------------------------------------+
|| 30-42 || Z-value                                  |
||       || 13 bit encoded decimal                   |
+--------+-------------------------------------------+
|| 43-55 || Reference Temperature (RT)               |
||       || 13 bit encoded decimal                   |
+--------+-------------------------------------------+
|| 56-68 || D-value at RT                            |
||       || 13 bit encoded decimal                   |
+--------+-------------------------------------------+
|| 69-76 || Target `Log Reduction`_                  |
||       || 8 bit encoded decimal                    |
+--------+-------------------------------------------+

Food Safe Mode 
**************

3 bit enumeration, enumerating the mode of food safety calculations.

- ``0``: Simplified                     
- ``1``: Integrated
- ``2-7``: Reserved

Product
*******

10 bit enumeration, enumerating the various food categories for which safety
calculations are available. These values have different encodings in Simplified
and Integrated modes. 

**Simplified Mode**

The Simplified values are used by firmware to determine the food safety rules to
follow. 

- ``0``: Default
- ``1``: Any poultry
- ``2``: Beef cuts
- ``3``: Pork cuts
- ``4``: Veal cuts
- ``5``: Lamb cuts
- ``6``: Ground meats
- ``7``: Ham, fresh or smoked
- ``8``: Ham, cooked and reheated
- ``9``: Eggs
- ``10``: Fish & shellfish
- ``11``: Leftovers
- ``12``: Casseroles

**Integrated Mode**

For Integrated mode, while this value is stored in firmware, it's only for 
sync purposes. The values are interpreted exclusively by the client in 
Integrated mode; the firmware performs the food safety calculations based on
the other values supplied. Note: The missing values are for deprecated food categories.
The deprecated categories, while covered by a new category, are still supported for
backward compatibility.

- ``0``: Poultry (Default)
- ``1``: Meats
- ``2``: Meats (Ground, Chopped, or Stuffed)
- ``4``: Poultry (Ground, Chopped, or Stuffed)
- ``13``: Seafood
- ``14``: Seafood (Ground or Chopped)
- ``15``: Dairy - Milk (<10% fat)
- ``16``: Other
- ``17``: Seafood (Stuffed)
- ``18``: Eggs
- ``19``: Eggs yolk
- ``20``: Eggs white
- ``21``: Dairy - Creams (>10% fat)
- ``22``: Dairy - Ice Cream Mix, Eggnog
- ``1023``: Custom

Serving
*******

3 bit enumeration, enumerating the various serving options for which safety 
calculations are available.

- ``0``: Served Immediately
- ``1``: Cooked and Chilled
- ``2-7``: Reserved

Decimal Encoding
****************

The 13-bit encoded decimal format used for the threshold temperature,
Z-value, reference temperature, and D-value @ reference temperature is:

    value = (raw value * 0.05)


Food Safe Status
----------------

The food safe status is expressed in a packed 8-byte field, indicating the current
status of the configured Food Safe program:

+--------+--------------------------------+
| Bits   | Description                    |
+========+================================+
|| 1-3   || `Food Safe State`_            |
||       || 3 bit enumeration             |
+--------+--------------------------------+
|| 4-11  || `Log Reduction`_              |
||       || 8 bit encoded decimal         |
+--------+--------------------------------+
|| 12-27 || Seconds above threshold       |
||       || 16 bit unsigned integer       |
+--------+--------------------------------+
|| 28-59 || Food Safe log sequence number |
||       || 32 bit unsigned integer       |
+--------+--------------------------------+

Food Safe State
***************

3 bit enumeration, enumerating the current state of the food safe program.

- ``0``: Not Safe
- ``1``: Safe
- ``2``: Safety Impossible
- ``3-7``: Reserved

Log Reduction
*************

8 bit encoded decimal, indicating the log reduction achieved by the current
Integrated food safe program. The log reduction is expressed in units of 
0.1 log reduction steps. Representable values are 0.0 to 25.5 log reduction steps.
In Simplified mode, this value will always be 0.

    Log Reduction = (raw value * 0.1)


Alarm Status
----------------

The alarm status is a packed 16-bit (2-byte) field that contains information
about the configuration and status for an individual alarm.

====== ========================
Bits   Description
====== ========================
1      `Set`_
2      `Tripped`_
3      `Alarming`_
4-16   `Alarm Temperature`_
====== ========================

Set
***

1 if the alarm is set. 0 if not.

Tripped
*******

1 if the alarm is currently tripped. 0 if not.

Alarming
********

1 if the alarm is currently alarming. 0 if it is off or has been silenced.

Alarm Temperature
*****************

The alarm temperature is a packed 13-bit field that represents the alarm
temperature in 0.1°C steps with a range of -20 to 799 degrees Celsius.

    Alarm Temperature = (raw value * 0.1 C) - 20 C.
