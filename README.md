# OpenWrt for Airtel / Nokia AAP321NK (Qualcomm IPQ5018)

Custom OpenWrt firmware for the **Airtel / Nokia AAP321NK** Wi-Fi 6 router powered by the Qualcomm IPQ5018 SoC.

---

## 🚀 Working Status & Resolved Issues

* **Wi-Fi 6 Fully Functional:** Dual-band wireless is operational on 2.4 GHz (IPQ5018) and 5 GHz (QCN6122 via `ath11k`) with stock board calibration.
* **Ethernet & LAN/WAN Fixed:** Port mapping and the integrated QCA8337 Gigabit switch are operational for all LAN/WAN ports.
* **Sysupgrade Resolved:** Fixed MTD partition targets for the non-standard Qualcomm dual-bank layout, enabling seamless `sysupgrade` execution without bricking or write errors.
