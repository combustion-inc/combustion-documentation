*************************************
Display Bluetooth Low Energy (BLE) Spec
*************************************

:status: DRAFT

This document describes how Combustion Inc. Displays send and receive 
data over BLE.

Display is a Repeater Node, and also has additional functionality. This
means it conforms to the MeatNet Node BLE Specification in:

Sphinx link:
:doc:`/meatnet_node_ble_specification`.

GitHub link:
`MeatNet Node BLE Specification <./meatnet_node_ble_specification.rst>`_

This document details additional features and differences specific to the Display
beyond what's included in the MeatNet Node BLE Specification.

.. contents:: Table of Contents

Advertising
###########

The Display interleaves Display-specific advertisements between MeatNet Node advertisements.
MeatNet Node advertisements contain the repeated data for probes. Display advertisements
include information specific to this device.

For the base MeatNet Node advertising format, see:

Sphinx link:
:doc:`/meatnet_node_ble_specification#advertising`.

GitHub link:
`MeatNet Node BLE Specification <./meatnet_node_ble_specification.rst#advertising>`_

Display Device Info
-------------------

When advertising its own device info, the Display uses the following format:

.. _bluetooth company ids: https://www.bluetooth.com/specifications/assigned-numbers/company-identifiers/

=================================== ===== ==========================================
Field                               Bytes Value
=================================== ===== ==========================================
Vendor ID                           2     ``0x09C7`` (see `Bluetooth company IDs`_)
Product Type                        1     ``0x04`` (Display)
Serial Number                       10    Node serial number
Display Preferences                 1     See `Display Preferences`_.
Reserved                            11    Reserved
=================================== ===== ==========================================


GATT Services and Characteristics
#################################

Sphinx link:
:ref:`See MeatNet Node GATT Services and Characteristics <node_gatt_services_and_characteristics>`

GitHub link:
`See MeatNet Node GATT Services and Characteristics <./meatnet_node_ble_specification.rst#gatt-services-and-characteristics>`_


UART Messages
#############

Display is a MeatNet repeater Node and supports all messages in:

Sphinx link:
:ref:`MeatNet Node UART Messages <node_uart_messages>`.

GitHub link:
`MeatNet Node UART Messages <./meatnet_node_ble_specification.rst#uart-messages>`_

Display-specific UART Messages
----------------------------

Display Status (``0x80``)
***********************

Sends notification with a Display's status. There is no response for this message.

Request Payload
~~~~~~~~~~~~~~~

================================== ======== ===== =====================================================
Value                              Format   Bytes Description
================================== ======== ===== =====================================================
Serial Number                      uint8_t  10    Display serial number
Timer Status                       uint8_t  13    See `Timer Status`_
Battery Status                     uint8_t  2     See `Battery Status`_
================================== ======== ===== =====================================================


Common Data Formats
###################

This document defines several data formats that are common between advertising
data and characteristic data.

Display Preferences
-------------------

Display preferences are expressed in a packed 8-bit (1-byte) field:

+------+---------------------------+
| Bits | Description               |
+======+===========================+
| 1    | `High Radio Power`_       |
+------+---------------------------+
| 2    | `No Room For Nodes`_      |
+------+---------------------------+
| 3-8  | Reserved                  |
+------+---------------------------+

High Radio Power
****************

High Radio Power is expressed as a 1-bit boolean field that indicates whether
the device transmits at high radio power (+8 dBm) or normal power (+0 dBm).

+------+--------------------------------------------------+
| Bit  | Description                                      |
+======+==================================================+
|| 1   || High Radio Power:                               |
||     || * ``0``: Normal power (+0 dBm)                  |
||     || * ``1``: High power (+8 dBm)                    |
+------+--------------------------------------------------+

No Room For Nodes
*****************

No Room For Nodes is expressed as a 1-bit boolean field. The Display sets it
while it holds 3 incoming connections from other MeatNet Nodes, so that its
fourth incoming connection stays free for phones and apps. Nodes do not connect
to a Node advertising it; phones and apps ignore it.

+------+--------------------------------------------------+
| Bit  | Description                                      |
+======+==================================================+
|| 2   || No Room For Nodes:                              |
||     || * ``0``: Other Nodes may connect                |
||     || * ``1``: Other Nodes should not connect         |
+------+--------------------------------------------------+

Sphinx link:
:ref:`See MeatNet Node Incoming Connections <node_incoming_connections>`

GitHub link:
`See MeatNet Node Incoming Connections <./meatnet_node_ble_specification.rst#incoming-connections>`_

Timer Status
------------

The timer status is expressed in a packed 13-byte field. All time values are in seconds.

+----------+----------------------------+
| Bits     | Description                |
+==========+============================+
|| 1-32    || Timer current value       |
+----------+----------------------------+
|| 33-64   || Timer initial value       |
+----------+----------------------------+
|| 65-96   || Timer surpassed value     |
+----------+----------------------------+
|| 97-98   || Timer Mode:               |
||         || * ``0``: Count up         |
||         || * ``1``: Count down       |
||         || * ``2``: Reserved         |
||         || * ``3``: Reserved         |
+----------+----------------------------+
|| 99      || Alarm Status:             |
||         || * ``0``: Alarm off        |
||         || * ``1``: Alarm on         |
+----------+----------------------------+
|| 100     || Timer Running:            |
||         || * ``0``: timer off        |
||         || * ``1``: timer running    |
+----------+----------------------------+
|| 101-104 || Reserved                  |
+----------+----------------------------+

Battery Status
--------------

The battery status is expressed in a packed 2-byte field.

+----------+----------------------------+
| Bits     | Description                |
+==========+============================+
|| 1-8     || Battery Level             |
||         || * ``0``: OK               |
||         || * ``1``: Low              |
||         || * ``2``: Critical         |
+----------+----------------------------+
|| 9-16    || Battery State             |
||         || * ``0``: Not charging     |
||         || * ``1``: Charging         |
||         || * ``2``: Fully charged    |
+----------+----------------------------+
