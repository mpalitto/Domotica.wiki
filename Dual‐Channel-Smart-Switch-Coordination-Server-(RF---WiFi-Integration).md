🧭 Project Intent Description

The goal of this project is to unify control and state synchronization for home automation switches that can be operated through both WiFi and RF (radio frequency) channels.

Currently, two independent servers handle these interfaces — one for WiFi devices and another for RF devices. This project aims to make them cooperate seamlessly by introducing a shared communication and coordination layer based on MQTT messaging.

Through a system of topics (for commands, state updates, and control claims), both servers can:

Share the current state of each switch in real time.

Ensure only one server controls a switch at a given time (“claiming” mechanism).

Use heartbeat monitoring to automatically detect inactive controllers and reassign control when needed.

Prioritize the WiFi controller when both are active, while allowing the RF controller to take over if the WiFi one goes offline.

This ensures consistent, conflict-free operation of smart switches regardless of which communication channel (RF or WiFi) is used, providing a resilient hybrid control system for home automation.

***
```
                        +----------------------+
                        |     User Interface   |
                        | (App, Dashboard, etc)|
                        +----------+-----------+
                                   |
                                   |  Publishes/Receives
                                   |  switch/<name>/state
                                   |  switch/<name>/cmd
                                   v
                      +----------------------------------+
                      |           MQTT Broker             |
                      |      (e.g., Mosquitto)            |
                      +----------------------------------+
                           ^                ^
                           |                |
        Publishes/          |                |          Publishes/
        Subscribes to:      |                |          Subscribes to:
        - switch/<name>/cmd |                |          - switch/<name>/cmd
        - switch/<name>/state                |          - switch/<name>/state
        - switch/<name>/controlledBy         |          - switch/<name>/controlledBy
                           |                |
                           |                |
     +--------------------------------+    +--------------------------------+
     |          WiFi Server           |    |           RF Server            |
     |  - Controls WiFi switches      |    |   - Controls RF switches       |
     |  - Publishes state updates     |    |   - Publishes state updates    |
     |  - Claims control (priority)   |    |   - Claims control if WiFi     |
     |  - Sends heartbeats            |    |     is offline                 |
     +----------------+---------------+    +---------------+----------------+
                          \                                 /
                           \                               /
                            \                             /
                             \                           /
                              v                         v
                     +----------------------------------------+
                     |            Physical Switches           |
                     | (Controlled via RF or WiFi channels)   |
                     +----------------------------------------+

```
<h2 data-start="394" data-end="422">🧭 Overview of the design</h2>
<p data-start="424" data-end="470">We’ll define <strong data-start="437" data-end="469">three MQTT topics per switch</strong>:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
<html><head></head><body>
<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th>Purpose</th>
      <th>Topic</th>
      <th>Example Message</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Command</td>
      <td><code>switch/&lt;name&gt;/cmd</code></td>
      <td><code>ON</code>, <code>OFF</code>, <code>TOGGLE</code></td>
    </tr>
    <tr>
      <td>State</td>
      <td><code>switch/&lt;name&gt;/state</code></td>
      <td><code>ON</code>, <code>OFF</code></td>
    </tr>
    <tr>
      <td>Control ownership</td>
      <td><code>switch/&lt;name&gt;/controlledBy</code></td>
      <td><code>RF</code>, <code>WiFi</code>, <code>Unclaimed</code></td>
    </tr>
  </tbody>
</table>

</body></html>
</div></div>
<hr data-start="738" data-end="741">
<h2 data-start="743" data-end="761">🧩 Design goals</h2>
<ol data-start="763" data-end="1083">
<li data-start="763" data-end="836">
<p data-start="766" data-end="836"><strong data-start="766" data-end="803">Only one server executes commands</strong> (no duplicate ON/OFF actions).</p>
</li>
<li data-start="837" data-end="885">
<p data-start="840" data-end="885"><strong data-start="840" data-end="859">State is shared</strong> across all subscribers.</p>
</li>
<li data-start="886" data-end="961">
<p data-start="889" data-end="961"><strong data-start="889" data-end="921">Control ownership is dynamic</strong> (servers can claim/unclaim switches).</p>
</li>
<li data-start="962" data-end="1008">
<p data-start="965" data-end="1008"><strong data-start="965" data-end="987">Wi-Fi has priority</strong> if both are alive.</p>
</li>
<li data-start="1009" data-end="1083">
<p data-start="1012" data-end="1083"><strong data-start="1012" data-end="1036">If a controller dies</strong>, control automatically reverts to <code data-start="1071" data-end="1082">Unclaimed</code>.</p>
</li>
</ol>
<hr data-start="1085" data-end="1088">
<h2 data-start="1090" data-end="1135">🧠 Core concept: Heartbeats and lease time</h2>
<p data-start="1137" data-end="1194">Each server sends a <em data-start="1157" data-end="1168">heartbeat</em> to the broker on a topic:</p>
<pre class="overflow-visible!" data-start="1195" data-end="1226"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">server</span></span><span>/&lt;</span><span><span class="hljs-type">name</span></span><span>&gt;/heartbeat
</span></span></code></div></div></pre>
<p data-start="1228" data-end="1236">Example:</p>
<pre class="overflow-visible!" data-start="1237" data-end="1302"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>server/rf/heartbeat  ONLINE
server/wifi/heartbeat  ONLINE
</span></span></code></div></div></pre>
<p data-start="1304" data-end="1424">Clients (or a lightweight monitor script) can watch these and detect if a heartbeat expires (no update after X seconds).</p>
<h3 data-start="1426" data-end="1452">Implementation details</h3>
<ul data-start="1453" data-end="1647">
<li data-start="1453" data-end="1520">
<p data-start="1455" data-end="1520">Heartbeat published every <strong data-start="1481" data-end="1495">10 seconds</strong> (with retained message).</p>
</li>
<li data-start="1521" data-end="1571">
<p data-start="1523" data-end="1571">Each heartbeat message includes a <strong data-start="1557" data-end="1570">timestamp</strong>.</p>
</li>
<li data-start="1572" data-end="1647">
<p data-start="1574" data-end="1647">If no update within <strong data-start="1594" data-end="1608">30 seconds</strong>, the controller is considered offline.</p>
</li>
</ul>
<hr data-start="1649" data-end="1652">
<h2 data-start="1654" data-end="1674">⚙️ Behavior logic</h2>
<p data-start="1676" data-end="1722">Let’s walk through what happens operationally:</p>
<h3 data-start="1724" data-end="1748">1. <strong data-start="1731" data-end="1748">Startup phase</strong></h3>
<p data-start="1749" data-end="1775">Each server subscribes to:</p>
<pre class="overflow-visible!" data-start="1776" data-end="1818"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">switch</span></span><span><span class="hljs-regexp">/+/</span></span><span>controlledBy
</span><span><span class="hljs-keyword">switch</span></span><span><span class="hljs-regexp">/+/</span></span><span>cmd
</span></span></code></div></div></pre>
<p data-start="1820" data-end="1842">Each server publishes:</p>
<pre class="overflow-visible!" data-start="1843" data-end="1874"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>server/&lt;</span><span><span class="hljs-built_in">type</span></span><span>&gt;/heartbeat
</span></span></code></div></div></pre>
<p data-start="1875" data-end="1905">repeatedly with its timestamp.</p>
<hr data-start="1907" data-end="1910">
<h3 data-start="1912" data-end="1937">2. <strong data-start="1919" data-end="1937">Claiming logic</strong></h3>
<p data-start="1938" data-end="1960">Each switch starts as:</p>
<pre class="overflow-visible!" data-start="1961" data-end="2005"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">switch</span></span><span><span class="hljs-regexp">/&lt;name&gt;/</span></span><span>controlledBy </span><span><span class="hljs-type">Unclaimed</span></span><span>
</span></span></code></div></div></pre>
<h4 data-start="2007" data-end="2041">a. RF server sees “Unclaimed”</h4>
<p data-start="2042" data-end="2052">It checks:</p>
<ul data-start="2053" data-end="2123">
<li data-start="2053" data-end="2085">
<p data-start="2055" data-end="2085">Is <code data-start="2058" data-end="2072">controlledBy</code> <code data-start="2073" data-end="2084">Unclaimed</code>?</p>
</li>
<li data-start="2086" data-end="2123">
<p data-start="2088" data-end="2123">Is Wi-Fi heartbeat stale or absent?</p>
</li>
</ul>
<p data-start="2125" data-end="2152">If yes → RF claims control:</p>
<pre class="overflow-visible!" data-start="2153" data-end="2190"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">switch</span></span><span><span class="hljs-regexp">/&lt;name&gt;/</span></span><span>controlledBy </span><span><span class="hljs-type">RF</span></span><span>
</span></span></code></div></div></pre>
<h4 data-start="2192" data-end="2237">b. Wi-Fi server sees “Unclaimed” or “RF”</h4>
<p data-start="2238" data-end="2248">It checks:</p>
<ul data-start="2249" data-end="2420">
<li data-start="2249" data-end="2292">
<p data-start="2251" data-end="2292">Is Wi-Fi heartbeat alive (itself)? → yes.</p>
</li>
<li data-start="2293" data-end="2420">
<p data-start="2295" data-end="2374">Is it already RF-controlled but RF heartbeat is stale?<br data-start="2349" data-end="2352">
→ then it overrides:</p>
<pre class="overflow-visible!" data-start="2377" data-end="2420"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">switch</span></span><span>/&lt;name&gt;/controlledBy </span><span><span class="hljs-built_in">WiFi</span></span><span>
</span></span></code></div></div></pre>
</li>
</ul>
<p data-start="2421" data-end="2462">Wi-Fi always overrides if both are alive.</p>
<hr data-start="2464" data-end="2467">
<h3 data-start="2469" data-end="2496">3. <strong data-start="2476" data-end="2496">Command handling</strong></h3>
<p data-start="2497" data-end="2557">When any client (e.g. app, automation, or web UI) publishes:</p>
<pre class="overflow-visible!" data-start="2558" data-end="2588"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">switch</span></span><span><span class="hljs-regexp">/lamp/</span></span><span>cmd </span><span><span class="hljs-type">TOGGLE</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2589" data-end="2641">Only the <em data-start="2598" data-end="2621">currently controlling</em> server executes it.</p>
<p data-start="2643" data-end="2660">That server will:</p>
<ol data-start="2661" data-end="2732">
<li data-start="2661" data-end="2683">
<p data-start="2664" data-end="2683">Perform the action.</p>
</li>
<li data-start="2684" data-end="2732">
<p data-start="2687" data-end="2694">Update:</p>
<pre class="overflow-visible!" data-start="2698" data-end="2732"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">switch</span></span><span><span class="hljs-regexp">/lamp/</span></span><span>state </span><span><span class="hljs-type">ON</span></span><span>
</span></span></code></div></div></pre>
</li>
</ol>
<p data-start="2734" data-end="2792">All UIs subscribed to <code data-start="2756" data-end="2772">switch/+/state</code> update immediately.</p>
<hr data-start="2794" data-end="2797">
<h3 data-start="2799" data-end="2836">4. <strong data-start="2806" data-end="2836">Controller death detection</strong></h3>
<p data-start="2837" data-end="2881">If no heartbeat from a controller after 30s:</p>
<ul data-start="2882" data-end="3133">
<li data-start="2882" data-end="3133">
<p data-start="2884" data-end="2945">A small monitor script (or even the other controller) checks:</p>
<ul data-start="2948" data-end="3133">
<li data-start="2948" data-end="3073">
<p data-start="2950" data-end="3016">If the missing controller was <code data-start="2980" data-end="2994">controlledBy</code> any switch → publish:</p>
<pre class="overflow-visible!" data-start="3021" data-end="3073"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">switch</span></span><span><span class="hljs-regexp">/&lt;name&gt;/</span></span><span>controlledBy </span><span><span class="hljs-type">Unclaimed</span></span><span>
</span></span></code></div></div></pre>
</li>
<li data-start="3076" data-end="3133">
<p data-start="3078" data-end="3133">The active controller will then claim it automatically.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="3135" data-end="3138">
<h2 data-start="3140" data-end="3167">🧰 Implementation pieces</h2>
<h3 data-start="3169" data-end="3211"></h3>