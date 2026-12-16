---
title: "How to Fix Slow PS5 Download Speeds: Wi-Fi and DNS Guide"
description: "Step-by-step console network setup to switch from congested 2.4GHz to 5GHz, configure Cloudflare DNS, and stop download throttling on PS5."
published: 2026-12-15
tool: general
---
**Fixing slow PS5 download speeds requires switching your wireless band from 2.4GHz to 5GHz, manually inputting faster DNS servers like Cloudflare (1.1.1.1), and verifying your router's Quality of Service settings.** Addressing these bottlenecks prevents crawl speeds when managing massive files, such as downloading large titles outlined in the [PS5 Pre-Load Explained](/guides/what-does-pre-load-mean-on-ps5/) guide.

## Moving through PS5 Network Settings for Band Selection

By default, the PlayStation 5 often negotiates a connection on the overcrowded 2.4GHz Wi-Fi frequency band if both bands share a single SSID name on your home router. The 2.4GHz band suffers from severe interference from household appliances, Bluetooth devices, and neighboring routers, capping realistic throughput well below modern broadband speeds. 

Force the console onto the high-throughput 5GHz band by executing this exact menu path:

1. Navigate to the top right of the home screen and select **Settings** (the gear icon).
2. Scroll down and select **Network**, then choose **Settings**.
3. Select **Set Up Internet Connection**.
4. Highlight your currently connected Wi-Fi network and press the **Options** button on your DualSense controller.
5. Select **Wi-Fi Frequency Bands** from the flyout menu.
6. Change the setting from **Automatic** to **5GHz Only**. 

Note that the 5GHz band has shorter range and poorer wall penetration than 2.4GHz. If your router is located behind multiple thick walls or on another floor, staying on 5GHz may reduce signal strength, making a wired Ethernet connection or a Wi-Fi mesh node necessary.

## Manual DNS Configuration and Packet Resolution

Internet Service Provider default Domain Name System (DNS) servers often route connection requests inefficiently, leading to delayed handshake times and reduced initial download chunk retrieval rates. Replacing ISP defaults with public resolvers like Cloudflare or Google optimizes address resolution paths.

Configure custom DNS servers through the advanced connection parameters:

1. Go to **Settings** > **Network** > **Settings** > **Set Up Internet Connection**.
2. Highlight your active network connection and press the **Options** button, then select **Advanced Settings**.
3. Scroll down to **DNS Settings** and change it from Automatic to **Manual**.
4. Enter **1.1.1.1** as the **Primary DNS** (Cloudflare) or **8.8.8.8** (Google).
5. Enter **1.0.0.1** as the **Secondary DNS** (Cloudflare) or **8.8.4.4** (Google).
6. Leave the **Proxy Server** as Do Not Use and **MTU Settings** on Automatic unless troubleshooting specific packet fragmentation issues.

Test the connection immediately afterward via **Settings > Network > Connection Status > Test Internet Connection** to verify that download and upload metrics reflect your broadband tier.

## Wi-Fi Band and DNS Configuration Options Compared

<div class="table-wrap"><table>
<thead>
<tr>
<th>Configuration Method</th>
<th>Expected Speed Impact</th>
<th>Setup Complexity</th>
<th>Primary Bottleneck Resolved</th>
</tr>
</thead>
<tbody>
<tr>
<td>Default ISP DNS + 2.4GHz Wi-Fi</td>
<td>Low (Often capped under 50 Mbps)</td>
<td>None (Plug and play)</td>
<td>None; high interference and slow routing</td>
</tr>
<tr>
<td>ISP DNS + Forced 5GHz Wi-Fi</td>
<td>Medium-High (Up to 300-500 Mbps)</td>
<td>Low (Menu toggle)</td>
<td>Wireless congestion and frequency interference</td>
</tr>
<tr>
<td>Cloudflare DNS (1.1.1.1) + 5GHz</td>
<td>High (Maxes out your ISP tier)</td>
<td>Medium (Manual entry)</td>
<td>Slow handshake latency and poor DNS resolution</td>
</tr>
<tr>
<td>Wired Ethernet (CAT6) + Custom DNS</td>
<td>Maximum (Gigabit+ line speeds)</td>
<td>High (Physical cable run)</td>
<td>Packet loss, jitter, and Wi-Fi attenuation</td>
</tr>
</tbody>
</table></div>

## Advanced Ethernet and MTU Troubleshooting

If switching frequency bands and updating DNS addresses fails to resolve sub-par throughput, the physical link layer requires inspection. Copper quality and Maximum Transmission Unit (MTU) sizing dictate how smoothly data packets flow between Sony content delivery networks and local hardware storage.

Inspect physical and packet-level variables with these protocols:

* **Upgrade to CAT6 or CAT6a Cables:** Older CAT5e cables can degrade over long runs or near electrical interference. CAT6 wiring supports gigabit speeds reliably up to 100 meters without crosstalk degradation.
* **Evaluate MTU Parameters:** The standard Ethernet MTU is 1500 bytes. Lowering this value manually in Advanced Settings is rarely necessary unless your specific broadband carrier mandates PPPoE tunneling with smaller packet payloads. Incorrectly lowering MTU introduces unnecessary packet fragmentation and reduces effective throughput.
* **Background Application Suspension:** Active game downloads throttle automatically when another application or game runs in the foreground or actively connects to multiplayer servers. Press the PlayStation button to open the control center, check active downloads, and suspend any running titles.

## Official Sources and Verification

- **[PlayStation Support]:** [PS5 Network Connection Guide](https://www.playstation.com/en-us/support/) – Official troubleshooting documentation for network hardware and connection diagnostics on PlayStation consoles.
