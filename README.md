I want to solve advanced packaging problems from the materials and process side (thin films, etch, interconnect). I run experiments and calculations, and write down the conditions and the numbers.

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="cuzmayb, 정효준 Hyojun Jung, semiconductor packaging. A concept cross-section of a stacked package: a GPU and an HBM stack on an interposer and a glass substrate. Four numbered markers show where the problems sit: 1 voids in the bonding layers, 2 heat between the chips, 3 signal loss under the water channel, 4 coating and filling deep vias.">
</p>

## Problems I am working on

The numbers match the markers in the section above.

1. **Voids in the bonding layers.** [HBM void screening](https://cuzmayb.com/en/projects/hbm-void-thermal): a 1D model that finds bonding-layer voids in an HBM stack from the transient thermal response Zth(t), without cutting the chip. With no unit-to-unit spread it catches voids from 2.5 % area over 90 % of the time. The data is synthetic. There is no measurement on stacked dies.
2. **Heat between the chips.** [HBM cooling module](https://cuzmayb.com/en/projects/hbm-cooling-rack): a water channel in the gap between GPU and HBM, scaled up into a server cooling module and a closed loop for a 72-GPU rack, designed in Fusion 360. There is no flow or thermal analysis at design conditions.
3. **Signal loss under the channel.** [HBM channel SI](https://cuzmayb.com/en/projects/gpu-hbm-channel-si): how much the interposer signal lines degrade when that water sits 95 µm above them, solved in HFSS. The baseline without water is done. The comparison with water is in progress.
4. **Coating and filling deep vias.** [TGV copper fill](https://cuzmayb.com/en/projects/tgv-copper-filling): ultrasonic agitation in copper electroplating of through-glass vias gave a void-free fill and cut the plating time from 12 to 11 hours. [ALD · ALE process review](https://cuzmayb.com/en/projects/atomic-layer-process): a literature review of why TSVs need ALD and why ALE's etch per cycle wavers.

## Contact

[Site](https://cuzmayb.com/en) · [한국어](https://cuzmayb.com) · [LinkedIn](https://www.linkedin.com/in/cuzmayb) · cuzmayb@gmail.com

<!--
owner: cuzmayb. last reviewed: 2026-12-11.
review when: 새 프로젝트를 사이트에 올릴 때, HFSS 물 유무 비교 완료, 냉각 모듈 해석 추가.
-->
