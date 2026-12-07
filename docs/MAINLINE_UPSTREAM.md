# Mainline Linux Kernel Upstream Tracker (`torvalds/linux`)

All hardware enablement and bugfixes developed on live **Microsoft Surface Pro X SQ2 (`Qualcomm SC8180X`, `carina`)** hardware are being upstreamed step by step to mainline Linux (`torvalds/linux`) as clean, atomic subsystem series on `lore.kernel.org`, coordinated with active community and Qualcomm series.

## 1. Active & Merged Mainline Patch Series (`Robert Ijtsma` — 15 Series, 38 Patches)

| # | Series | Subsystem Tree | Patches | Status | `lore.kernel.org` / Upstream Link |
|---|---|---|---|---|---|
| 1 | **`net: ipa`: add Qualcomm SC8180X (IPA v4.1) support (`v2`)** | `netdev/net-next` | 3 | **Merged in `net-next`** (`46cc04db0cb0`, `b6515b7ef3c9`, `294cb48bac47`; `Reviewed-by:` Simon Horman, Alex Elder, Krzysztof Kozlowski) | [lore](https://lore.kernel.org/r/20261126-qcom-ipa-sc8180x-v2-0-89eba621da95@gmail.com) · [net-next](https://git.kernel.org/netdev/net-next/c/294cb48bac47) |
| 2 | **`media: qcom: camss`: VFE/CSID/video stream & cleanup fixes (`v2`)** | `linux-media` | 5 | **4/5 Merged in `media.git/next`** (`e4912b440ab9`, `219cdb69090c`, `e7c03fedf123`, `c5cc8968a112`; `Reviewed-by:` Loic Poulain, Bryan O'Donoghue) | [lore](https://lore.kernel.org/r/20261124-camss-fixes-v2-0-231a5523cd59@gmail.com) |
| 3 | **`drm/msm/dpu: sc8180x`: restore `MDP_DP_PHY_INTF_SEL` on resume (`v1`)** | `dri-devel` / `msm` | 1 | **Approved** (`Reviewed-by:` Konrad Dybcio) — awaiting `msm-next` pickup | [lore](https://lore.kernel.org/r/20261124-drm-msm-dpu-sc8180x-resume-v1-1-a6201f43136d@gmail.com) |
| 4 | **`arm64: dts: qcom: sc8180x`: add IMEM and IPA SoC nodes (`v4`)** | `linux-arm-msm` / `dt` | 3 | **Under review (`v4`)** — `Acked-by:` Krzysztof Kozlowski (`1/3`), `Reviewed-by:` Konrad Dybcio (`2/3`), incorporates `2279111cca4b` IPA consolidation | [lore](https://lore.kernel.org/r/20261206-sc8180x-dts-ipa-v4-0-ec706490b5bc@gmail.com) |
| 5 | **`media: i2c: ov7251`: reset settle, autosuspend & non-continuous clock (`v5`)** | `linux-media` | 3 | **Reviewed (`v5`)** — `Reviewed-by:` Andy Shevchenko (`1/3..3/3`), `Tested-by:` Antoine Pichot (`2/3`); redundant DT YAML patch dropped per Krzysztof Kozlowski | [lore](https://lore.kernel.org/r/20261207-ov7251-strobe-ncont-v5-0-74e17dbc55d9@gmail.com) |
| 6 | **`iio: light: tcs3430`: ams OSRAM CIE 1931 XYZ & ALS driver (`v6`)** | `linux-iio` / `dt` | 2 | **Under review (`v6`)** — `Reviewed-by:` Krzysztof Kozlowski (`1/2`), addresses Andy Shevchenko's `v5` C review | [lore](https://lore.kernel.org/r/20261207-iio-tcs3430-v6-0-85274d6e0baa@gmail.com) |
| 7 | **`drm/msm/dp`: AUX reset & `HPD_REFTIMER` fixes without internal HPD (`v4`)** | `dri-devel` / `msm` | 4 | **Under review (`v4`)** — split into 4 single-issue patches with exact `Fixes:` tags | [lore](https://lore.kernel.org/r/20261206-drm-msm-dp-aux-resume-v4-0-d5de744e8e45@gmail.com) |
| 8 | **`net: ipa`: IPA v4.1 post-review QSB & register/data cleanups (`v1`)** | `netdev/net-next` | 3 | **Under review (`net-next`)** — `Suggested-by:` Alex Elder (`.max_reads_beats = 120` & style alignment) | [lore](https://lore.kernel.org/r/20261206-qcom-ipa-sc8180x-qsb-v1-0-07c845ffa369@gmail.com) |
| 9 | **`media: qcom: camss`: Titan 17x VFE Lite & CSID fixes (`v1`)** | `linux-media` | 5 | **Under review (`v1`)** | [lore](https://lore.kernel.org/r/20261127-camss-titan17x-fixes-v1-0-541ab39e5889@gmail.com) |
| 10 | **`soundwire: qcom`: WCD AHB bridge serialization & FIFO init (`v2`)** | `soundwire` | 2 | **Under review (`v2`)** | [lore](https://lore.kernel.org/r/20261126-qcom-soundwire-fixes-v2-0-07075d571c6c@gmail.com) |
| 11 | **`media: i2c: ov13858`: clamp minimum analogue (`0x80`) & digital (`1024`) gain to `1.0x` (`v2`)** | `linux-media` | 1 | **Under review (`v2`)** — rebased onto `media-committers/next` (`0b19af378cd`) | [lore](https://lore.kernel.org/r/20261207-ov13858-min-gain-v2-1-ca4c3bf897f2@gmail.com) |
| 12 | **`arm64: dts: qcom: sc8180x`: Camera Control Interface (`cci0` & `cci1`) support (`v2`)** | `linux-i2c` / `msm` / `dt` | 2 | **Under review (`v2`)** — `Reviewed-by:` Vladimir Zapolskiy (`1/2`), `bias-disable` per Loic Poulain | [lore](https://lore.kernel.org/r/20261207-sc8180x-cci-v2-0-8f9cb9e33cba@gmail.com) |
| 13 | **`clk: qcom: dispcc-sm8250`: `clk_rcg2_shared_no_init_park_ops` for `mdp_clk_src` (`v1`)** | `linux-clk` / `msm` | 1 | **Under review (`v1`)** — prevents boot-splash MDP FIFO underrun on `2880x1920` UEFI handoff | [lore](https://lore.kernel.org/r/20261207-clk-dispcc-sm8250-mdp-no-init-park-v1-1-fc8847e5dc3d@gmail.com) |
| 14 | **`arm64: dts: qcom: sc8180x`: SLIMbus (`slim`/`slimbam`) & ADSP APR audio services (`v2`)** | `linux-arm-msm` / `sound` / `dt` | 2 | **Under review (`v2`)** — SID mask `0x8` & `23` SLIMBAM pipes (`0x2a000`) per Konrad Dybcio | [lore](https://lore.kernel.org/r/20261207-sc8180x-audio-dts-v2-0-76fa3de4de5c@gmail.com) |
| 15 | **`regulator: qcom-rpmh`: support XOB-configured LDO and SMPS rails via `cmd-db` (`v1`)** | `regulator` / `msm` | 1 | **Under review (`v1`)** — honors `cmd-db` VRM `v1.0+` `XOB` (`aux_data = 2`) on `ldoe14`, `smpc8`, `ldoc1`, `ldoc8`, `ldoe7`, `ldoe15` | [lore](https://lore.kernel.org/r/20261207-qcom-rpmh-regulator-xob-v1-1-be75eba9b1ba@gmail.com) |
| — | **`remoteproc: qcom`: SC8180X SLPI DSP support (`v1`)** | `remoteproc` / `qcom` | 2 | **Withdrawn** in favor of Val Packett's earlier `SC8180X SLPI v2` ([lore](https://lore.kernel.org/r/20261104080200.135431-1-val@packett.cool)) | [lore](https://lore.kernel.org/r/20261122-sc8180x-slpi-v1-0-345903fafc96@gmail.com) |

---

## 2. Coordinated Community & Qualcomm Series (`lore.kernel.org`)

- **Surface Pro X Base DTS (`cambria` / `carina` / `caspar`), SSAM Registry, RTC & QSEECOM**: Posted by **Val Packett** ([`[PATCH 0/5]`](https://lore.kernel.org/r/20261104070441.74127-1-val@packett.cool)); SQ2 LTE (`carina`) DMI CHIDs & DT review feedback (`&qupv3_id_2`, GPIO 121 Hall lid switch, 3.15 GHz CPU4 OPPs) provided ([lore](https://lore.kernel.org/all/CAPcTEm9F+Cu2SQdpeYxK-_XrUt1G3xSEgeDn3RQT-tk-Bu+dkQ@mail.gmail.com/)).
- **SC8180X SLPI Remoteproc/FastRPC, `MM0` BCM Keepalive & Adreno 685 (`a680_hwcg` / GMEM)**: Posted by **Val Packett** (`[PATCH v2 0/2]` SLPI, `[PATCH 0/4]` `drm/msm/a6xx`, `[PATCH]` `interconnect: qcom: sc8180x`).
- **Qualcomm TEE Firmware TPM 2.0 (`qcom.tz.tpm`)**: Posted by **Kuldeep Singh** (Qualcomm, `[PATCH v5 0/3] Add TPM support via Qualcomm TEE TPM TA`).
- **eDP Panel (`LP129WT112684`), `spi-hid` SPX Touch Digitizer & `ath10k` WCN3990 WPA3 PMF**: Posted by **Tawheed Makhdoomi** (`drm/panel-edp`, `HID: spi-hid` RFC).
- **OmniVision OV13858 DT Binding, Regulators & 15.5× Max Gain**: Posted by **George Neacsu** (`[PATCH v2 0/2]`) and **Sergey Lebedev** (`[PATCH v5]` + `[PATCH v3]`), complemented by our `1.0x` minimum-gain clamp (`#11` above).
- **`SM8150` CAMSS + `phy-qcom-mipi-csi2` (Titan 175)**: Posted by **Andrew Gigena** ([`[PATCH v3 0/7]`](https://lore.kernel.org/r/20261106-sm8150-v7.4-rc1-camss-v3-0-0103e8a0bbcd@andrewgigena.dev)).

### Remaining Follow-Up Upstream Work (Post-Base Landing)
1. **`SC8180X` CSI2-PHY (`qcom,sc8180x-csi2-phy`) & CAMSS (`qcom,sc8180x-camss`)**: Build on top of Andrew Gigena's `SM8150` `phy-qcom-mipi-csi2` / Titan 175 series, our `sc8180x-cci` (`#12`), and our `camss-titan17x-fixes` (`#9`).
2. **RPMh `ldoe14` XOB / SPMI Camera LDO Rails, USB-C DP Alt Mode (`surface_typec`, with author Val Packett), Iris 1 / HFI4 Video Decoder (`0x0aa00000`), and SQ2 (`carina`) Board DTS Enablement** (`microsoft,surface-pro-x-sndcard` with `qcom,sdm845-sndcard` fallback, `&ipa` 4G LTE, `tcs3430@39` ALS, `&slim`/`wcd9340`/`wsa8815` audio, cameras, and `spi-hid` PM/D0 fixes) once the base series land.
