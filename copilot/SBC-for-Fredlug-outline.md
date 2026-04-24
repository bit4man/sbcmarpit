---
marp: true
theme: gaia
paginate: true
size: 16:9
class: invert
invert: true
transition: iris-in
---

<style>
section {
	position: relative;
	padding: 3.05rem 2.6rem 1.4rem 2.6rem;
	text-align: left;
}

section::before {
	content: "";
	position: absolute;
	left: 0;
	right: 0;
	top: 2.18rem;
	border-top: 1px solid rgba(255, 255, 255, 0.34);
	z-index: 1;
}

section h1 {
	position: absolute;
	top: 0.35rem;
	left: 2.6rem;
	right: 2.6rem;
	margin: 0;
	font-size: 1.2em;
	line-height: 1.2;
	white-space: nowrap;
	overflow: visible;
	z-index: 3;
}

section h2,
section p,
section ul,
section ol,
section table,
section div {
	text-align: left;
}

section > h2,
section > p,
section > ul,
section > ol,
section > table,
section > div {
	position: relative;
	z-index: 2;
}

section h2 {
	margin: 0 0 0.65rem 0;
	font-size: 0.92em;
}

section ul,
section ol,
section p,
section table,
section li {
	font-size: 0.86em;
}

section p {
	margin: 0.28rem 0 0.45rem 0;
}

section ul,
section ol {
	margin: 0.2rem 0 0.45rem 0;
	padding-left: 1.2em;
}

section li {
	margin: 0.16rem 0;
}

section table {
	width: 100%;
	border-collapse: collapse;
	font-size: 0.8em;
}

section th,
section td {
	border: 1px solid #666;
	padding: 0.28rem 0.42rem;
	vertical-align: top;
}

section th {
	background: rgba(255, 255, 255, 0.08);
}

section.dense-table table {
	font-size: 0.7em;
	table-layout: fixed;
	margin-top: -0.5em;
}

section.dense-table th,
section.dense-table td {
	padding: 0.16rem 0.26rem;
	line-height: 1.14;
}

section.dense-table td {
	overflow-wrap: anywhere;
}

section.with-right-image > h1,
section.with-right-image > h2,
section.with-right-image > ul,
section.with-right-image > p {
	width: 56%;
}

/* Title slide */
section.lead {
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	padding-top: 1rem;
	text-align: center;
}

section.lead::before {
	display: none;
}

section.lead h1 {
	position: relative;
	top: unset;
	left: unset;
	right: unset;
	width: 100%;
	font-size: 2.6em;
	text-align: center;
	white-space: normal;
	overflow: visible;
	text-overflow: unset;
	margin: 0 0 0.3rem 0;
	line-height: 1.1;
}

section.lead h2 {
	width: 100%;
	text-align: center;
	font-size: 0.95em;
	margin: 0;
}

.title-date {
	position: absolute;
	right: 2.6rem;
	bottom: 1.4rem;
	font-size: 0.75em;
	opacity: 0.75;
	margin: 0;
	z-index: 2;
}

section.with-collage > h1,
section.with-collage > h2,
section.with-collage > ul,
section.with-collage > p {
	width: 100%;
}

.slide-image {
	position: absolute;
	object-fit: contain;
	z-index: 1;
}

/* Shared algorithm for right-column images: same box, vertically centered. */
.right-column-image {
	left: 58%;
	top: 52%;
	width: 38%;
	height: 64%;
	transform: translateY(-50%);
	object-fit: contain;
	object-position: center center;
}

.title-board-1 {
	left: 3.4%;
	top: 66.8%;
	width: 24.3%;
	height: 28.8%;
}

.title-board-2 {
	left: 29.6%;
	top: 66.8%;
	width: 20.4%;
	height: 28.8%;
}

.title-board-3 {
	left: 51.6%;
	top: 66.8%;
	width: 23.1%;
	height: 28.8%;
}

.cpu-image { object-position: center center; }

.memory-image { object-position: center center; }

.devices-image { object-position: center center; }

.storage-image { object-position: center center; }

.desktop-image { object-position: center center; }

.sbc-collage-1 {
	left: 5.7%;
	top: 67.1%;
	width: 22.7%;
	height: 23.2%;
}

.sbc-collage-2 {
	left: 35.3%;
	top: 67.1%;
	width: 24.5%;
	height: 23.2%;
}

.sbc-collage-3 {
	left: 71.4%;
	top: 56.2%;
	width: 24.0%;
	height: 38.6%;
}

.compare-image {
	left: 16.4%;
	top: 22.4%;
	width: 63.9%;
	height: 75.8%;
}

.history-image {
	object-position: center top;
}

.brand-grid {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: 2rem;
	margin-top: 0.45rem;
}

.brand-list ul,
.brand-meta ul {
	margin: 0;
	padding-left: 1.4rem;
}

.brand-list li,
.brand-meta li {
	margin: 0.14rem 0;
}

.brand-list .active {
	color: #ffffff;
	font-weight: 700;
}

.brand-meta p {
	margin: 0 0 0.52rem 0;
	line-height: 1.2;
	font-size: 0.81em;
}

.brand-meta strong {
	font-weight: 700;
}

footer {
	white-space: nowrap;
	overflow: hidden;
	text-overflow: ellipsis;
	max-width: calc(100% - 4em);
}

section.invert {
	background: linear-gradient(135deg, #1e2e3a 0%, #0d1117 100%) !important;
}
</style>

<!-- _class: invert lead -->
# Single Board Computers
## An overview of <span style="color:#e8951d">SBC</span> for <span style="color:#e8951d">FredLUG</span>

<p class="title-date">April 2026</p>

<img class="slide-image title-board-1" src="../odp_extracted/Pictures/100002010000080000000556BA494862E37F2C09.png" alt="SBC image 1" />
<img class="slide-image title-board-2" src="../odp_extracted/Pictures/10000201000004B0000003B9482EE86BC7281D33.png" alt="SBC image 2" />
<img class="slide-image title-board-3" src="../odp_extracted/Pictures/100002010000010C000000BC9026733CD7571BAC.png" alt="SBC image 3" />

---

<!-- _class: invert with-right-image -->
# What Defines a Computer?

- **CPU**

<img class="slide-image right-column-image cpu-image" src="../odp_extracted/Pictures/1000020100000113000000B776B819E34CC6A0FE.png" alt="CPU illustration" />

---

<!-- _class: invert with-right-image -->
# What Defines a Computer?

- CPU
- **Main memory**

<img class="slide-image right-column-image memory-image" src="../odp_extracted/Pictures/1000020100000103000000C29217C918012603D0.png" alt="Memory illustration" />

---

<!-- _class: invert with-right-image -->
# What Defines a Computer?

- CPU
- Main memory
- **Input/output devices**

<img class="slide-image right-column-image devices-image" src="../odp_extracted/Pictures/10000201000001A9000000767D9056AA54A39C2C.png" alt="Peripheral devices illustration" />

---

<!-- _class: invert with-right-image -->
# What Defines a Computer?

- CPU
- Main memory
- Input/output devices
- **Persistent storage**

<img class="slide-image right-column-image storage-image" src="../odp_extracted/Pictures/1000020100000103000000C298E5E5EDCE8BAEAA.png" alt="Storage illustration" />

---

<!-- _class: invert with-right-image -->
# What Defines a Computer?

- CPU
- Main memory
- Input/output devices
- Persistent storage
- **Boot firmware (BIOS/UEFI or equivalent)**

<img class="slide-image right-column-image" src="../odp_extracted/Pictures/10000201000008000000047F57499B6A0631DBAD.png" alt="Boot firmware illustration" />

---

<!-- _class: invert with-right-image -->
# It’s all in a box

- Mainboard/Motherboard puts it all together
- Fairly large case
- Power supply
- Fans
- GPU(s)
- Lots of connections and extensions
- A modern computer is **modular** - you can customize to have just what you need
- (laptops not so much)

<img class="slide-image right-column-image desktop-image" src="../odp_extracted/Pictures/100000000000048000000800BA98447CB0A99DC4.jpg" alt="Desktop PC in tower case" />

---

<!-- _class: invert with-collage -->
# What an SBC Is (and Is Not)

- Full computer on a single board
- Often built around a System-on-a-Chip (SoC)
- Usually limited upgrade paths compared to desktop hardware
- Not the same as a microcontroller

<img class="slide-image sbc-collage-1" src="../odp_extracted/Pictures/1000020100000128000000AADB50E8AD5CF36E1C.png" alt="SBC example 1" />
<img class="slide-image sbc-collage-2" src="../odp_extracted/Pictures/1000020100000134000000A4CD8B4D175596C468.png" alt="SBC example 2" />
<img class="slide-image sbc-collage-3" src="../odp_extracted/Pictures/10000201000000F6000000CDE234F5EF502821F4.png" alt="SBC example 3" />

---

# Not a microcontroller

- Micro-controllers can often be confused for SBCs, but they are not
<br/>
- Very small memory footprint, often with no OS
- Microcontrollers are extremely simple (when compared) and slow by comparison
- Often built to do one task, and only one task
- No storage device except for a small onboard nonvolatile memory area
- An ESP32 may have only a few MB total, while many SBCs start at several GB of RAM

---

<!-- _class: invert with-large-image -->
# SBC vs 1990s PC

<!-- Large performance and integration gains are obvious even at the low end. -->

<img class="slide-image compare-image" src="../odp_extracted/Pictures/10000201000006000000040084D9C4CC8DB757E0.png" alt="SBC versus 1990s PC comparison" />

---

# It’s a full computer - compact - just not modular

- You can run your workstation on it
- You can get them with lots of memory, including 64 GB models
- CPUs are not slow, even if they are not the absolute fastest
- A single, sometimes two, NVMe or SSD drives may fit in the box
- It does not use a standard PC power cable, and power consumption is low
- It can mount behind a monitor and become nearly invisible
- You can run Fedora, Ubuntu, RHEL, and similar OSes on many of them

And they are very affordable: from about $30 to thousands, with many solid options around $200.

---

<!-- _class: invert dense-table -->
# Key Characteristics

| **Characteristic** | **Description** | **Why it Matters** |
| --- | --- | --- |
| Integrated Components | Components are built in: CPU, GPU, I/O, Wi-Fi, and more | Reduces size, cost, and complexity |
| System-on-a-Chip (SoC) | CPU, memory controller, graphics, and I/O on a single chip | Better efficiency and simpler manufacturing, often with no fan needed |
| GPIO Pins | Pins for sensors, LEDs, and other hardware | Essential for robotics, embedded control, and IoT |
| Compact | Small form factor, often breadbox sized or smaller | Useful for embedded and constrained spaces |
| Low Power Consumption | Much lower energy use than traditional desktops | Lower running cost and less heat |
| Removable Storage | SD cards, microSD, USB drives, eMMC, flash, and more | Easy upgrades and flexible OS choices |

---

<!-- _class: invert with-right-image -->
# The History of SBC

- MMD-1 based on the 8080 around 1976
- BBC Micro and Acorn Electron in the early to mid-1980s
- When the PC market exploded, lack of expandability made SBCs less popular
- Raspberry Pi in the 2010s restarted broad SBC growth
- By the late 2010s and 2020s, many everyday computers were effectively single-board systems

<img class="slide-image right-column-image history-image" src="../odp_extracted/Pictures/10000201000000FA000000A7A1CEE9A04C87DAF4.png" alt="Historical SBC image" />

---
# Where's SBC's in 2026?

- Mainstream
- Mature
- AI-capable

Or in plain english, they're getting really useful - not just a niche.

---

# Linux and SBCs

- Linux is commonly used for SBCs
- Wide support for SoC architectures, meaning not just x86
	- ARM, and others
- Rich driver ecosystem for GPIO and related hardware
- Lots of distributions to choose between: RaspiOS, Ubuntu, Arch, Fedora, and more
- All open source, easy to customize
- Constraints and potential issues
	- Some SBCs use proprietary hardware that requires proprietary firmware or drivers
	- Boot loaders and Wi-Fi support may require non-free software
	- Some applications still need more performance or addon boards

---

<!-- _class: invert dense-table -->
# Why use SBCs?

| **Use Case** | **Why SBC** |
| --- | --- |
| Education / Learning & Prototyping | Low cost, enough compute power, GPIO and Linux support, and a safe way to tinker |
| Embedded Systems & IoT | Small, power efficient, can run headless, and good for sensors, controllers, and automation |
| Home Labs / Servers | Lightweight servers for media streaming, file serving, VPN, Pi-hole, and more |
| Robotics / Drones / Cameras | Lightweight, low-power platforms with direct hardware access |
| Industrial / Rugged Applications | Reliability, low maintenance, and a small footprint |
| Edge Computing | Processing data near the source before sending results over the network |

---

<!-- _class: invert dense-table -->
# Comparing SBCs to the traditional PC of the past

| **Area** | **SBC** | **Traditional PC** |
| --- | --- | --- |
| CPU Performance | ARM and some x86 single-chip multi-core processors | Single processor, slower, static frequency, and high power usage |
| Memory | Often 1 to 16 GB or more, modern LPDDR, usually soldered | 8 to 64 MB DIMMs, much slower |
| Storage | Removable cards, SSD, eMMC, smaller form factor, and much faster | Spinning hard drives, often noisy and power hungry |
| Expansion & I/O | Limited expansion, fewer high-end slots | Full slots and broad expansion for video, sound, and networking |
| Size & Power | Very small form factor, tens of watts or less | Large physical size with substantial power supplies |
| Cost & Accessibility | Low cost and broadly accessible to hobbyists and educators | Historically expensive, with high-end systems still costly today |

---
<!--
_class: invert lead
-->
# Popular SBC Brands
---

# Popular Brands

<div class="brand-grid">
<div class="brand-list">
<ul>
<li class="active">Raspberry Pi</li>
<li>BeagleBoard/BeagleBone</li>
<li>Pine64</li>
<li>Odroid</li>
<li>Khadas</li>
<li>NVIDIA Jetson</li>
<li>Libre Computer, Orange Pi, Banana Pi, Rock Pi and more</li>
</ul>
</div>
<div class="brand-meta">
<p><strong>Founded</strong>: Foundation in 2012 (UK)</p>
<p><strong>Strengths</strong>: Very large community; lots of software and distro support. Excellent for education, prototyping, general-purpose Linux SBC work, and a strong ecosystem of cases and accessories.</p>
<p><strong>Example Models</strong>: RPi 4, RPi 5, Pi 400, Pi 500 Plus</p>
<p><strong>Considerations</strong>: Price to performance is not the best; advanced features like high I/O bandwidth and AI/NPU support lag behind some other boards.</p>
</div>
</div>

---

# Popular Brands

<div class="brand-grid">
<div class="brand-list">
<ul>
<li>Raspberry Pi</li>
<li class="active">BeagleBoard/BeagleBone</li>
<li>Pine64</li>
<li>Odroid</li>
<li>Khadas</li>
<li>NVIDIA Jetson</li>
<li>Libre Computer, Orange Pi, Banana Pi, Rock Pi and more</li>
</ul>
</div>
<div class="brand-meta">
<p><strong>Founded</strong>: 2008, with BeagleBone Black and related boards following later</p>
<p><strong>Strengths</strong>: Good open community focus, strong for embedded, industrial, and real-time I/O work.</p>
<p><strong>Example Models</strong>: BeagleBone Black, BeagleV-Ahead</p>
<p><strong>Considerations</strong>: Usually less raw performance than higher-end boards, with fewer high-speed ports and a less capable GPU.</p>
</div>
</div>

---

# Popular Brands

<div class="brand-grid">
<div class="brand-list">
<ul>
<li>Raspberry Pi</li>
<li>BeagleBoard/BeagleBone</li>
<li class="active">Pine64</li>
<li>Odroid</li>
<li>Khadas</li>
<li>NVIDIA Jetson</li>
<li>Libre Computer, Orange Pi, Banana Pi, Rock Pi and more</li>
</ul>
</div>
<div class="brand-meta">
<p><strong>Founded</strong>: Around 2015</p>
<p><strong>Strengths</strong>: Broad set of boards and adjacent hardware aimed at makers and tinkerers.</p>
<p><strong>Example Models</strong>: ROCK64, Pine A64, Star64 (RISC-V)</p>
<p><strong>Considerations</strong>: Software support can be less mature, and firmware, drivers, or documentation may lag. Picking the right model matters.</p>
</div>
</div>

---

# Popular Brands

<div class="brand-grid">
<div class="brand-list">
<ul>
<li>Raspberry Pi</li>
<li>BeagleBoard/BeagleBone</li>
<li>Pine64</li>
<li class="active">Odroid (Hardkernel)</li>
<li>Khadas</li>
<li>NVIDIA Jetson</li>
<li>Libre Computer, Orange Pi, Banana Pi, Rock Pi and more</li>
</ul>
</div>
<div class="brand-meta">
<p><strong>Founded</strong>: South Korea, known for higher-performance ARM SoCs and good build quality</p>
<p><strong>Strengths</strong>: High performance, stronger CPU and GPU options for some workloads, and useful for media center and gaming scenarios.</p>
<p><strong>Example Models</strong>: Odroid N2+, Odroid C4</p>
<p><strong>Considerations</strong>: More expensive, smaller community, fewer OS options, less documentation, and often higher power and heat.</p>
</div>
</div>

---

# Popular Brands

<div class="brand-grid">
<div class="brand-list">
<ul>
<li>Raspberry Pi</li>
<li>BeagleBoard/BeagleBone</li>
<li>Pine64</li>
<li>Odroid (Hardkernel)</li>
<li class="active">Khadas</li>
<li>NVIDIA Jetson</li>
<li>Libre Computer, Orange Pi, Banana Pi, Rock Pi and more</li>
</ul>
</div>
<div class="brand-meta">
<p><strong>Founded</strong>: Around 2016</p>
<p><strong>Strengths</strong>: Premium maker boards, strong multimedia capabilities, high-end I/O, and some models with NPUs.</p>
<p><strong>Example Models</strong>: Khadas VIM3 Pro, VIM4, Edge series</p>
<p><strong>Considerations</strong>: Higher board price, smaller community than Raspberry Pi, fewer accessories, and a more niche product line.</p>
</div>
</div>

---
# Popular Brands

<div class="brand-grid">
<div class="brand-list">
<ul>
<li>Raspberry Pi</li>
<li>BeagleBoard/BeagleBone</li>
<li>Pine64</li>
<li>Odroid (Hardkernel)</li>
<li>Khadas</li>
<li class="active">NVIDIA Jetson</li>
<li>Libre Computer, Orange Pi, Banana Pi, Rock Pi and more</li>
</ul>
</div>
<div class="brand-meta">
<p><strong>Founded</strong>: NVIDIA established the Jetson line for embedded AI, robotics, and accelerated workloads</p>
<p><strong>Strengths</strong>: Strong in AI, ML, computer vision, robotics, and neural-network acceleration.</p>
<p><strong>Example Models</strong>: Jetson Nano, Jetson Orin series</p>
<p><strong>Considerations</strong>: Expensive, higher power consumption, larger thermal requirements, and you pay for the GPU even if you do not need it.</p>
</div>
</div>

---

# Popular Brands

<div class="brand-grid">
<div class="brand-list">
<ul>
<li>Raspberry Pi</li>
<li>BeagleBoard/BeagleBone</li>
<li>Pine64</li>
<li>Odroid (Hardkernel)</li>
<li>Khadas</li>
<li>NVIDIA Jetson</li>
<li class="active">Libre Computer, Orange Pi, Banana Pi, Rock Pi and more</li>
</ul>
</div>
<div class="brand-meta">
<p><strong>Founded</strong>: Various smaller hobbyist and maker brands, often clones or alternatives to Raspberry Pi</p>
<p><strong>Strengths</strong>: Cheap alternatives, good for tinkering and low-cost projects, and often available in unusual form factors.</p>
<p><strong>Example Models</strong>: Orange Pi 5, Rock Pi 4</p>
<p><strong>Considerations</strong>: Support can be spotty. Documentation, upstream kernel support, and firmware may lag, and hardware quality can vary.</p>
</div>
</div>

---

# What to look for when comparing

- More boards now include NPUs for AI acceleration
- More support for higher-speed storage such as eMMC and NVMe
- Better thermal design with heatsinks, fan options, and chassis design
- Some boards are embracing open hardware and open firmware, including RISC-V work
- There is always a tradeoff between price, features, and support
* Price - let's not forget price

---

# The affordable isn't so affordable anymore

<div style="display:grid; grid-template-columns:1fr 1fr; grid-template-rows:1fr 1fr; gap:0.4em; height:88%">
<div style="display:flex; flex-direction:column; align-items:center">
<span style="font-size:0.7em; font-weight:bold; margin-bottom:0.2em">RPi 3B</span>
<img src="../pictures/Raspberry%20Pi%203b%20price%20history.png" style="width:100%; flex:1; object-fit:contain">
</div>
<div style="display:flex; flex-direction:column; align-items:center">
<span style="font-size:0.7em; font-weight:bold; margin-bottom:0.2em">RPi 4B</span>
<img src="../pictures/Raspberry%20Pi%204b%20price%20history.png" style="width:100%; flex:1; object-fit:contain">
</div>
<div style="display:flex; flex-direction:column; align-items:center">
<span style="font-size:0.7em; font-weight:bold; margin-bottom:0.2em">Pi Zero 2W</span>
<img src="../pictures/Raspberry%20Pi%20Zero%202W%20price%20history.png" style="width:100%; flex:1; object-fit:contain">
</div>
<div style="display:flex; flex-direction:column; align-items:center">
<span style="font-size:0.7em; font-weight:bold; margin-bottom:0.2em">RPi 5 (8GB)</span>
<img src="../pictures/Rpi5%208GB%20Price%20history.png" style="width:100%; flex:1; object-fit:contain">
</div>
</div>

---

# Vendor ecosystem risk

- **Support longevity** — some boards get firmware and kernel updates for 2–3 years, then go quiet
- **Documentation** — quality ranges from excellent (RPi) to sparse PDFs written in Chinese
- **Reach** — many budget vendors (Orange Pi, Banana Pi, Rock Pi) are Chinese companies; forums, wikis, and support channels may be slow or inaccessible outside China
- **Supply chain** — availability can disappear suddenly; cases, accessories, and spare parts often follow

<!--
Longevity examples to mention:
- Banana Pi BPI-M1 (2014): community largely moved on within 2–3 years; mainline kernel support lagged for years
- Orange Pi One/PC (2015–16): manufacturer pivoted to newer models quickly; original boards left with minimal updates
- Rockchip RK3188 boards (2013–14): driver and firmware support ended abruptly as Rockchip moved to RK3288/RK3399
- Contrast: Raspberry Pi Foundation has committed to long-term support — RPi 4 (2019) still fully supported in 2026
- BeagleBone Black (2013) still receives kernel updates — open hardware and TI backing helped
-->

---

# It's not just the board

![bg vertical right:35% width:400px A Raspberry PI5 Powersupply](../pictures/rpi5-powersupply.jpg)
![bg width:400px](../pictures/sdcard-rpi.jpg)

## You'll need more to just use it
- Keyboard/Mouse
- Monitor (HDMI)
- Power supply
- High performing SD card (not the cheap ones)

---

# It's not just the board

![bg right:35% width:400px](../pictures/emmc.jpg)

## Optional but good to have
- M.2 NVMe
- eMMC (instead of SD card)
- WiFi module
- Case
- Real time clock

<!--
I bought this "$150" Orange Pi 5 Plus for close to $500 with case, NVMe, wifi etc. Be careful when comparing price and features!

Storage options explained:
- SD card: removable flash card, cheapest and most flexible — swap the card to change OS. Slower than other options and wears out faster under heavy writes. Use a high-endurance or A2-rated card, not the cheap ones from the checkout lane.
- eMMC: soldered or module-based flash, directly on the board. Much faster and more reliable than SD card. Not removable in most designs — you commit to one OS install, but it behaves more like a real drive.
- M.2 NVMe SSD: fastest option by far, similar to what's in a modern laptop. Not all SBCs support it natively — check the board specs. Adds cost but makes the board feel like a real desktop for storage-heavy workloads.

Quick rule of thumb: SD card for tinkering and OS swapping, eMMC for a stable daily-driver setup, NVMe when you need real storage performance.
-->

---

# It's not just the board

![bg right:35% width:400px](../pictures/OrangePi5Plus.jpg)

## Cases, cooling, and the physical ecosystem
- Off-the-shelf cases vary widely — popular boards (RPi, Orange Pi 5) have many options; niche boards often have none
- Active cooling matters — some boards throttle under load without a heatsink or fan
- 3D-printed cases widely available on Printables and Thingiverse for popular boards
- Factor physical ecosystem costs in when comparing board prices

---
<!-- _footer: https://www.dell.com/en-us/shop/wyse-endpoints-and-software/wyse-5070-thin-client/spd/wyse-5070-thin-client -->
# Popular SBCs are staying high

![bg right:40% width:500](../pictures/Wyse%205070.png)

## The Wyse 5070

- Price $811 - does include power, case.
- You need to add
	+ Memory
	+ Storage (NVMe)
	+ Size eMMC for need (is 16G going to be enough?)
	+ Other: 10G SFP+ NIC and much more

---
# SBCs are cheaper if ...

- You don't add every feature that your traditional PC/laptop has
- Spending $300 + case + memory + SDCARD + ....... = $$$$

Is this affordable Linux computing in 2026?

* Only if you compare to the prices of traditional gaming desktops.

---

# Ask yourself …

- Do I need AI acceleration, high I/O, media handling, robotics support, or sensor pins?
- How good is the Linux distribution support? Is there an active community, or is it mostly proprietary?
- Can I get enough boards, spare parts, cases, screens, and power supplies?
- Would paying more now save power, time, or support headaches later?
- Will the board receive updates, bug fixes, firmware, and kernel support for long enough?

---

# What’s this NPU thing?

- Neural Processing Units
- Architecture
	- Specialized circuitry for tensor operations such as matrix multiplications and convolutions
	- Optimized for low-precision arithmetic such as INT8 instead of FP32
	- Tight integration with system memory
- Strengths
	- Much higher performance per watt for inference workloads
	- Faster at operations like dot products and activation functions
	- Often embedded directly onto the SoC, similar to smartphones
- Limitations
	- Less flexible than GPUs for broad compute tasks
	- Typically focused on inference, not training
	- Benefits vary depending on model type and software stack

---

# In short …

- GPUs dominate AI training, such as NVIDIA in data centers
- NPUs dominate inference on edge devices and small form-factor systems like SBCs

---

<!-- _class: invert dense-table -->
# NPU-capable SBCs — what's out there

| **Board** | **NPU** | **Performance** | **Notes** |
| --- | --- | --- | --- |
| RPi 5 + Hailo-8L AI Kit | Hailo-8L | 13 TOPS | ~$70 add-on, best-documented consumer option |
| RPi 5 + Hailo-8 | Hailo-8 | 26 TOPS | ~$100 add-on |
| Rockchip RK3588 boards | Built-in | 6 TOPS | Orange Pi 5+, Radxa Rock 5B, Khadas Edge2 etc. |
| NVIDIA Jetson Orin Nano | Built-in | 40 TOPS | Expensive — you pay for the GPU whether you need it or not |

---

# What can you actually do with it?

- Real-time object and person detection — YOLOv8 at 30fps+ on Hailo
- Local speech-to-text — Whisper, no cloud, no subscription
- Home Assistant local voice — fully offline, no privacy concerns
- Small LLMs via Ollama or llama.cpp on ARM64 — Llama 3.2 3B, Phi-3 Mini run, slowly but they run
- Home security camera with on-device inference — no footage leaving your network

Software stack maturity varies — Hailo+RPi 5 is the most polished option today, Rockchip RKNN toolkit is functional but rougher around the edges

---

# Popular Brands - honorable mentions

- Intel NUC (Next Unit of Computing)
	- ASRock NUC BOX
	- Simply NUC
	- Minisforum
- ARM-based SBCs
	- RPi 5
	- ODROID
	- Rockchip boards such as Orange Pi 5 Plus and Khadas
	- NVIDIA Jetson
- Other brands
	- Zotac ZBOX Pico
	- Gigabyte BRIX
	- Beelink

---
<!-- _class: invert with-right-image -->
# The NUC that was - to the NUC of today

<img class="slide-image" style="left:62%; top:12%; width:35%; height:38%; object-fit:contain" src="../pictures/Geekom%20NUC.png" />
<img class="slide-image" style="left:62%; top:54%; width:35%; height:38%; object-fit:contain" src="../pictures/SuperMicro%20NUC.png" />

- INTEL discontinued NUC in July 2023
- Passed the product and trademarks to ASUS
  - Manufactures ASUS NUC - Replacing Gen10-13
- Other manufacturers producing similar mini PCs
	- Geekom: GEEKOM IT12 Mini PC (Intel i7)
	- Supermicro SYS-E100-13AD-*

---

# Summary / final pitch

- SBCs are excellent for compact, affordable, low-power compute
	- Particularly if you do not need desktop-style expansion
- If you need very high performance, very large memory, or heavy graphics, desktops and servers still matter
- When choosing an SBC:
	- Check whether the boot firmware is proprietary
	- Check the SoC architecture, performance, and power profile
	- Check your I/O needs: USB, display, GPIO, and networking
	- Check storage options and whether removable storage matters
	- Check community and Linux distro support for the board you want

---

# Q&A

Thank you
