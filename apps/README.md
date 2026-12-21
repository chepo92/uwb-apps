<!--
#
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
#  KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
#
-->

# UWB APPs

## Overview

This repo contains a series of examples for studying UWB networks and discover the uwb-core APIs. Collectivly uwb-app and uwb-core contain the essential building blocksfor a UWB enabled system. The examples use a device independent APIs and run out-of-the-box an all of Decawave products. The example are also platform independent and run out-of-the-box on a host of hardware platform. See respective example directories for usage.

```
├── desense                  // Desense testing app
├── listener                 // Sniffer/listener app
├── ota_uwb_master           // OTA over UWB/BLE demonstration, master sends to slave
├── ota_uwb_slave            // OTA over UWB/BLE demonstration, master sends to slave
├── rtdoa_node               // Reverse Time Differene of Arrival node example
├── rtdoa_tag                // Reverse Time Differene of Arrival tag example
├── streaming                // Streaming example
├── tdoa_tag                 // Blink service app intended for TDOA ranging scheme
├── twr_aloha                // Two-Way-Ranging without TDMA, Aloha-style
├── twr_nrng_tdma            // Two-Way-Ranging n ranges with n+2 messages, using with TDMA scheme
├── twr_node_tdma            // Two-Way-Ranging example with TDMA scheme, node
├── twr_tag_tdma             // Two-Way-Ranging example with TDMA scheme, tag
└── README.md                // This file

```
