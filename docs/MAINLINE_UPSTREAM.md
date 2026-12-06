# Mainline Linux Kernel Upstream Tracker (`torvalds/linux`)

All hardware enablement and bugfixes developed on live **Microsoft Surface Pro X SQ2 (`Qualcomm SC8180X`)** hardware are being upstreamed step by step to mainline Linux (`torvalds/linux`) as clean, atomic subsystem series on `lore.kernel.org`.

## 1. Active & Merged Mainline Patch Series (11 Series)

| # | Series | Subsystem Tree | Patches | Status | `lore.kernel.org` / Upstream Link |
|---|---|---|---|---|---|
| 1 | **`net: ipa`: add Qualcomm SC8180X (IPA v4.1) support (`v2`)** | `netdev/net-next` | 3 | **Merged in `net-next`** (`46cc04db0cb0`, `b6515b7ef3c9`, `294cb48bac47`; `Reviewed-by:` Simon Horman, Alex Elder, Krzysztof Kozlowski) | [lore](https://lore.kernel.org/r/20261126-qcom-ipa-sc8180x-v2-0-89eba621da95@gmail.com) · [net-next](https://git.kernel.org/netdev/net-next/c/294cb48bac47) |
| 2 | **`media: qcom: camss`: VFE/CSID/video stream & cleanup fixes (`v2`)** | `linux-media` | 5 | **4/5 Merged in `media.git/next`** (`e4912b440ab9`, `219cdb69090c`, `e7c03fedf123`, `c5cc8968a112`; `Reviewed-by:` Loic Poulain, Bryan O'Donoghue) | [lore](https://lore.kernel.org/r/20261124-camss-fixes-v2-0-231a5523cd59@gmail.com) |
| 3 | **`drm/msm/dpu: sc8180x`: restore `MDP_DP_PHY_INTF_SEL` on resume (`v1`)** | `dri-devel` / `msm` | 1 | **Approved** (`Reviewed-by:` Konrad Dybcio) — awaiting `msm-next` pickup | [lore](https://lore.kernel.org/r/20261124-drm-msm-dpu-sc8180x-resume-v1-1-a6201f43136d@gmail.com) |
| 4 | **`media: i2c: ov7251`: reset settle, autosuspend & non-continuous clock (`v4`)** | `linux-media` / `dt` | 4 | **Under review (`v4`)** — `Reviewed-by:` Andy Shevchenko (`1/4`, `2/4`, `4/4`), `Tested-by:` Antoine Pichot (`2/4`) | [lore](https://lore.kernel.org/r/20261206-ov7251-strobe-ncont-v4-0-f4562c3cf5b5@gmail.com) |
| 5 | **`arm64: dts: qcom: sc8180x`: add IMEM and IPA SoC nodes (`v4`)** | `linux-arm-msm` / `dt` | 3 | **Under review (`v4`)** — `Reviewed-by:` Konrad Dybcio (`2/3`), incorporates `2279111cca4b` IPA consolidation | [lore](https://lore.kernel.org/r/20261206-sc8180x-dts-ipa-v4-0-ec706490b5bc@gmail.com) |
| 6 | **`iio: light: tcs3430`: ams OSRAM CIE 1931 XYZ & ALS driver (`v5`)** | `linux-iio` / `dt` | 2 | **Under review (`v5`)** — `Reviewed-by:` Krzysztof Kozlowski (`1/2`), per-channel `iio_gts` (`lux` & CIE 1931 `nW/m^2`) | [lore](https://lore.kernel.org/r/20261206-iio-tcs3430-v5-0-2b7a3318913a@gmail.com) |
| 7 | **`drm/msm/dp`: AUX reset & `HPD_REFTIMER` fixes without internal HPD (`v4`)** | `dri-devel` / `msm` | 4 | **Under review (`v4`)** — split into 4 single-issue patches with exact `Fixes:` tags | [lore](https://lore.kernel.org/r/20261206-drm-msm-dp-aux-resume-v4-0-d5de744e8e45@gmail.com) |
| 8 | **`net: ipa`: IPA v4.1 post-review QSB & register/data cleanups (`v1`)** | `netdev/net-next` | 3 | **Under review (`net-next`)** — `Suggested-by:` Alex Elder (`.max_reads_beats = 120` & style alignment) | [lore](https://lore.kernel.org/r/20261206-qcom-ipa-sc8180x-qsb-v1-0-07c845ffa369@gmail.com) |
| 9 | **`media: qcom: camss`: Titan 17x VFE Lite & CSID fixes (`v1`)** | `linux-media` | 5 | **Under review (`v1`)** | [lore](https://lore.kernel.org/r/20261127-camss-titan17x-fixes-v1-0-541ab39e5889@gmail.com) |
| 10 | **`remoteproc: qcom`: add SC8180X SLPI DSP support (`v1`)** | `remoteproc` / `qcom` | 2 | **Under review (`v1`)** | [lore](https://lore.kernel.org/r/20261122-sc8180x-slpi-v1-0-345903fafc96@gmail.com) |
| 11 | **`soundwire: qcom`: WCD AHB bridge serialization & FIFO init (`v2`)** | `soundwire` | 2 | **Under review (`v2`)** | [lore](https://lore.kernel.org/r/20261126-qcom-soundwire-fixes-v2-0-07075d571c6c@gmail.com) |

---

## 2. Next Mainline Waves Toward Full `torvalds/linux` Support

### Wave 2A — Independent Subsystems (Ready to Submit Without Waiting)
1. **Base Surface Pro X Devicetree (`sc8180x-microsoft-surface-pro-x.dtsi` + `-sq1.dts` / `-sq2.dts`)**:
   - Bring up the base board DT in `arch/arm64/boot/dts/qcom/` using already-mainline bindings (`microsoft,surface-prox` in `qcom.yaml`): CPU OPPs (up to 3.15 GHz on SQ2), `reserved-memory`, NVMe (`pcie3`), `eDP` 2880×1920 + PWM backlight, Adreno 685 GPU, Hall-sensor lid switch (`SW_LID` on GPIO 121), buttons, `WCN3998` Wi-Fi/BT, `MPSS`/`ADSP`/`CDSP` remoteprocs, and Surface Aggregator Module (`serial-hub` SSAM on UART for Type Cover, battery, AC, RTC, and thermal sensors).
2. **`clk: qcom: videocc-sm8150` + `sc8180x.dtsi` Video Codec Nodes**:
   - Add `qcom,sc8180x-videocc` compatible and SoC `videocc` / `venus` nodes.
3. **`media: i2c: ov13858` Devicetree & Sensor Controls**:
   - Add `ovti,ov13858.yaml` DT schema, `reset-gpios`, regulators, V4L2 orientation/rotation properties, and unity analog gain floor.
4. **`arm64: dts: qcom: sc8180x` Camera Subsystem (`cci0`, `csiphy0..3`, `camss`)**:
   - Wire up the SC8180X camera SoC nodes on top of mainline `camcc-sc8180x`.
5. **`platform/surface` SSAM `USC` Type-C Port Controller**:
   - Upstream Surface Aggregator `USC` client registration and `typec` mux/orientation/DP Alt Mode driver for Surface Pro X.

### Wave 2B — Board Node Enablement Follow-Ups (As Wave 1 Series Land in `linux-next`)
- Enable `&ipa` (`rmnet_ipa0` 4G LTE), `tcs3430@39` ambient light sensor, `&remoteproc_slpi` IMU/compass sensor hub, and all three cameras (`ov5693`, `ov13858`, `ov7251`) in `sc8180x-microsoft-surface-pro-x-sq2.dts`.
