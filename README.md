<div align="center">

<img src="docs/banner.png" alt="FPGA + dual DDR2 SO-DIMM board" width="100%"/>

**A 14-layer, 220 × 112 mm FPGA board layout with two DDR2 SO-DIMM memory channels, a 780-ball BGA, on-board switching regulators and DDR termination. Placed and routed in Siemens PADS Professional.**

![Layers](https://img.shields.io/badge/PCB-14%20layer-a855f7?style=for-the-badge)
![Memory](https://img.shields.io/badge/memory-2%C3%97%20DDR2%20SO--DIMM-3b82f6?style=for-the-badge)
![BGA](https://img.shields.io/badge/BGA-780%20ball-ef4444?style=for-the-badge)
![Vias](https://img.shields.io/badge/vias-1%2C893-14b8a6?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/layout_all.png" alt="All signal layers" width="100%"/>
<sub>All seven signal layers: the 780-ball BGA in the centre, a DDR2 SO-DIMM channel on each side with its termination arrays, the 100-pin headers at the far left and right, and the switching regulators along the top and bottom edges.</sub>

## What it is

A layout portfolio piece. The circuit belongs to its owner, so this repo shows **the layout only**: images drawn from the board geometry, the stackup and the routing numbers. No schematic, netlist or project files are included.

The board carries an FPGA in a 780-ball fine-pitch BGA, two DDR2 SO-DIMM sockets, two 100-pin board-to-board headers, four switching regulators with their inductors, two DDR termination regulators, and the termination resistor arrays for both memory channels. DDR2 routing is the hard part of a board like this: dense BGA escape, matched byte lanes, a termination rail along each socket, and a clean reference plane under every high-speed layer.

## At a glance

| | |
|---|---|
| Size | 220 × 112 mm (8.67 × 4.42 in), 6 × 3.5 mm mounting holes |
| Layers | 14: 7 signal, 5 solid GND, 2 split power |
| Main parts | 780-ball BGA, 2 × DDR2 SO-DIMM (200-pin), 2 × 100-pin 1.27 mm headers |
| Parts | 360 (224 top, 136 bottom), 2,704 SMD pins |
| Nets | 454 |
| Vias | 1,893 (522 BGA fan-out, 1,371 standard) |
| Termination | 54 resistor arrays and 28 capacitor arrays along the two sockets |

## Layer stackup

| Layer | Type | Copper |
|---|---|---|
| L1 (top) | Signal | BGA escape, DDR2 termination arrays, regulators; GND fill and local power pours |
| L2 | Plane | GND |
| L3 | Signal | BGA inner-row escape (3.6–3.8 mil), DDR2 byte lanes; GND fill |
| L4 | Plane | GND |
| L5 | Signal | DDR2 byte lanes, I/O; GND fill |
| L6 | Plane | GND |
| L7 | Signal | I/O; GND fill |
| L8 | Plane | Split power, six regions |
| L9 | Plane | GND |
| L10 | Signal | I/O and 39 mil power links; GND fill |
| L11 | Plane | Split power, two regions |
| L12 | Signal | I/O and power links; GND fill |
| L13 | Plane | GND |
| L14 (bottom) | Signal | BGA decoupling, connector breakout; GND fill and a memory-supply pour |

Every inner signal layer sits next to a solid GND or power plane, so each one has a reference plane. GND is on 12 of the 14 layers: five solid planes plus fill on all seven signal layers.

## Routing

| Item | Value |
|---|---|
| Traces | 3.6–4.7 mil inside the BGA escape, 6–7.6 mil for DDR2 on the outer layers, 11.8–19.7 mil general, 39.4 mil power |
| BGA fan-out | 522 vias with a dedicated small padstack, one per ball between the pads |
| Other vias | 1,371 standard vias, many of them GND stitching around the BGA and regulators |
| Nets routed | 448 of 454 as traces; the other six are ground and supply nets that close their last connections through the planes |
| Length tuning | Serpentines on the DDR2 byte lanes on the inner layers |

<table>
<tr>
<td width="50%"><img src="docs/layout_top.png" alt="Top layer"/><br/><sub><b>Top (L1):</b> BGA escape, DDR2 termination resistor arrays beside each socket, the switching regulators with their inductors.</sub></td>
<td width="50%"><img src="docs/layout_bottom.png" alt="Bottom layer"/><br/><sub><b>Bottom (L14):</b> decoupling directly under the BGA and the connector breakout.</sub></td>
</tr>
<tr>
<td><img src="docs/layout_L3_L5.png" alt="Inner layers L3 and L5"/><br/><sub><b>L3 / L5:</b> BGA inner-row escape at 3.6–3.8 mil and DDR2 byte lanes with serpentine length tuning.</sub></td>
<td><img src="docs/layout_L7_L10_L12.png" alt="Inner layers L7, L10, L12"/><br/><sub><b>L7 / L10 / L12:</b> the rest of the BGA escape, runs out to the headers, and 39 mil power links.</sub></td>
</tr>
</table>

## Status

Placed and routed. Before fabrication it would still need a final Batch DRC, a DDR2 length report against the FPGA vendor's skew limits, an impedance stackup from the fab (about 50 Ω single-ended and 100 Ω differential), signal-integrity runs on the strobes and clocks, and fabrication outputs.

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads and part outlines were exported, then drawn with matplotlib: one colour per copper layer, pads in gold, vias in grey and part outlines in white. Nothing was changed or saved in the board.

## Applications

- Reference for DDR memory routing on an FPGA board
- Learning BGA fan-out and length tuning
- Portfolio example of high-layer-count layout

## FAQ

<details><summary><b>Why 14 layers?</b></summary>

A 780-ball BGA plus two DDR2 SO-DIMMs needs many signal layers and solid reference planes for controlled impedance.

</details>

<details><summary><b>Is it fly-by routing?</b></summary>

DDR2 SO-DIMMs use T-branch style routing; byte lanes are length matched to their strobes.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **DDR2 PCB layout** · **FPGA BGA fan-out** · **14 layer PCB** · **DDR length matching** · **high speed PCB design PADS** · **SO-DIMM routing**.


## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts"><img src="https://raw.githubusercontent.com/Prateek-elec/pads-professional-pcb-layouts/main/docs/banner.png" alt="PADS Professional PCB layouts"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts">17 more PADS layouts</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/custom-flight-controller-pcb/main/docs/banner.png" alt="STM32F405 flight controller"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb">STM32F405 flight controller</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=14-layer%20FPGA%20%2B%20dual%20DDR2%20SO-DIMM%20board%20layout&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Ffpga-ddr2-sodimm-board)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Ffpga-ddr2-sodimm-board)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>

---

<div align="center" id="support-this-project">

### ⭐ If this project helped you, give it a star

Stars help other engineers find it. Questions or ideas? Open an [issue](https://github.com/Prateek-elec/fpga-ddr2-sodimm-board/issues).

[![GitHub stars](https://img.shields.io/github/stars/Prateek-elec/fpga-ddr2-sodimm-board?style=social)](https://github.com/Prateek-elec/fpga-ddr2-sodimm-board/stargazers)
[![Share on X](https://img.shields.io/badge/Share-on%20X-000000?style=flat-square&logo=x)](https://twitter.com/intent/tweet?text=Check%20out%20fpga-ddr2-sodimm-board%20by%20%40Prateek-elec%20on%20GitHub%20&url=https%3A//github.com/Prateek-elec/fpga-ddr2-sodimm-board)
[![Share on LinkedIn](https://img.shields.io/badge/Share-on%20LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A//github.com/Prateek-elec/fpga-ddr2-sodimm-board)

**Need a PCB like this designed?** [I'm available for freelance work](mailto:prateeksarkar07@gmail.com?subject=Freelance%20PCB%20design) · [More projects](https://github.com/Prateek-elec)

</div>
