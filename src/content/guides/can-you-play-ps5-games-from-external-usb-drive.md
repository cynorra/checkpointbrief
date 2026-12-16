---
title: "Can You Play PS5 Games from an External USB Drive?"
description: "Learn whether native PS5 games run from external USB drives, how cold storage works, and how to configure compatible USB storage."
published: 2026-12-14
tool: general
---
**No, you cannot directly launch or play native PS5 games from an external USB drive due to bandwidth limitations.** However, USB drives serve as vital "cold storage" to archive native PS5 titles or directly run backward-compatible PS4 games, sparing players from multi-gigabyte re-downloads. Understanding the strict hardware constraints requires examining the technical matrix below.

## Understanding PS5 USB Drive Hardware Restrictions and Cold Storage

The PlayStation 5 utilizes a custom ultra-high-speed internal solid-state drive paired with a dedicated I/O controller capable of delivering 5.5 GB/s of raw data throughput. This hardware architecture is specifically engineered to stream assets dynamically for modern native titles, such as open-world blockbusters found on the [GTA 6 hub](/gta-6/). Standard external USB drives—even fast solid-state drives connected via USB 3.2 ports—typically max out around 10 Gbps (roughly 1.25 GB/s) in theoretical bandwidth, with real-world sustained read and write speeds significantly lower. 

Because native PS5 software relies on the proprietary internal SSD or a compatible PCIe Gen4 M.2 NVMe internal drive to function correctly, connecting an external USB drive only permits two functions for native software: storing archived game files ("cold storage") or playing backward-compatible PlayStation 4 games. Archiving games to a USB drive eliminates the need to redownload massive files over an internet connection when storage space runs low on the console. When returning to a native title, the data must be transferred back to the internal storage or an M.2 expansion drive before launch.

## Step-by-Step Guide to Archiving Native PS5 Games to USB

Players managing limited internal console capacity can offload titles without losing saved data or game progress. To move a native PS5 game to an external USB drive, navigate through the system interface using the following console menu path:

1. Turn on the console and navigate to the top-right corner of the home screen to select **Settings** (the gear icon).
2. Scroll down and select **Storage**.
3. Choose **Console Storage**, then select **Games and Apps**.
4. Navigate to the **Items You Can Move** tab.
5. Check the boxes next to the native PS5 games intended for archival.
6. Select **Move** and confirm the prompt. 

The console transfers the files to the external drive at speeds dictated by the connected drive type and the USB port specification. Reversing this process to bring a game back to the internal drive requires moving through to the **USB Extended Storage** tab within the same storage menu, selecting the archived title, and executing the move command.

## Native PS5 Versus PS4 Storage Capabilities

Hardware performance dictates where specific generations of software can run. The following matrix outlines the functional differences between storage mediums on the console.

<div class="table-wrap"><table>
<thead>
<tr>
<th>Storage Feature</th>
<th>External USB Drive</th>
<th>Internal Custom SSD</th>
<th>Internal M.2 NVMe SSD</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Play Native PS5 Games</strong></td>
<td>No (Cold Storage Only)</td>
<td>Yes (Direct Play)</td>
<td>Yes (Direct Play)</td>
</tr>
<tr>
<td><strong>Play PS4 Backward-Compatible Games</strong></td>
<td>Yes (Direct Play)</td>
<td>Yes (Direct Play)</td>
<td>Yes (Direct Play)</td>
</tr>
<tr>
<td><strong>Maximum Drive Capacity</strong></td>
<td>8 TB</td>
<td>System Fixed</td>
<td>8 TB</td>
</tr>
<tr>
<td><strong>Minimum Speed Requirement</strong></td>
<td>SuperSpeed USB (5 Gbps+)</td>
<td>Proprietary Custom Spec</td>
<td>PCIe Gen4 x4 (5,500 MB/s read)</td>
</tr>
</tbody>
</table></div>

Similar storage bandwidth considerations apply across competing hardware ecosystems, as detailed in guides covering [Xbox Series X|S Storage: Expansion Cards vs USB Drives](/guides/xbox-series-storage/), where proprietary expansion cards mirror the necessity of internal speeds for current-generation software.

## Formatting an External USB Drive for the Console

Before a USB drive can store any PlayStation software, the console must format it to a compatible file system. The drive must meet specific hardware criteria defined by Sony to ensure stability during data transfers.

1. Connect a compatible USB drive (minimum 250 GB, maximum 8 TB capacity, supporting SuperSpeed USB 3.0 or later) directly to one of the Type-A USB ports on the console. Note that USB hubs cannot be used for extended storage.
2. Open **Settings** from the home screen.
3. Select **Storage**, then choose **USB Extended Storage**.
4. Select **Format as USB Extended Storage**.
5. Read the warning message confirming that all existing data on the external drive will be erased, then select **Format**.

Once formatting completes, the drive becomes the default installation location for all backward-compatible PS4 applications and serves as the destination for archived native PS5 data packages.

## Official Sources and Verification

- **[PlayStation Support]:** [USB Extended Storage on PS5](https://www.playstation.com/en-us/support/hardware/ps5-extended-storage/) – Official technical specifications, capacity limits, and formatting guidelines for external USB drives on PlayStation hardware.
