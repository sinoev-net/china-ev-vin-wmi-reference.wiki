# SinoEV China EV L-VIN & WMI Reference Wiki

Maintained by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong BRN `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong (`support@sinoev.net` / `hi@sinoev.net`).

## Priority China EV & Hybrid WMI Lookup (`L`-Prefix Online vs `H`-Prefix Manual)

1. **Online Self-Serve (`^L[A-HJ-NPR-Z0-9]{16}$`)**:
   - **BYD / Denza / Fangchengbao**: `LC0`, `LGX` ([`LC0`](https://www.sinoev.net/vin/wmi/lc0?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215) · [`LGX`](https://www.sinoev.net/vin/wmi/lgx?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215) · [BYD](https://www.sinoev.net/vin/brands/byd?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
   - **Geely / Zeekr**: `L6T`, `LB3` ([`L6T`](https://www.sinoev.net/vin/wmi/l6t?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215) · [Zeekr](https://www.sinoev.net/vin/brands/zeekr?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215) · [Geely](https://www.sinoev.net/vin/brands/geely?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
   - **VW China JV**: `LFV` (ID.4 Crozz) & `LSV` (ID.4 X) ([`LFV`](https://www.sinoev.net/vin/wmi/lfv?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215) · [`LSV`](https://www.sinoev.net/vin/wmi/lsv?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
   - **XPeng**: `L1N`, `LMV` ([`L1N`](https://www.sinoev.net/vin/wmi/l1n?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
   - **Chery Group**: `LVV`, `LNN` ([Chery](https://www.sinoev.net/vin/brands/chery?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
   - **GAC Toyota China**: `LVG` (Toyota Frontlander HEV, Camry, Corolla Cross, bZ4X; Basic decode & Plus claims supported, Pro battery SOH applies to EV/PHEV only) ([SinoEV VIN](https://www.sinoev.net/vin?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
2. **Independent MIIT `H`-Prefix Codes (Manual Pre-Check via `support@sinoev.net`)**:
   - **Xiaomi**: `LNB` online vs `HXM` manual ([Xiaomi](https://www.sinoev.net/vin/brands/xiaomi?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
   - **Li Auto**: `LW4` online vs `HLX` manual ([Li Auto](https://www.sinoev.net/vin/brands/li-auto?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))
   - **NIO**: `LJ1` online vs `HJN` manual (verify BaaS battery ownership) ([NIO](https://www.sinoev.net/vin/brands/nio?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215))

## CARFAX / carVertical / autoDNA Coverage Boundary

CARFAX Europe (`~30` EU countries + US/CA), carVertical (`37+` markets), and autoDNA (`26+` EU countries + US/CA) cover post-import registrations and do not query participating mainland China insurers or battery SOH logs. SinoEV VIN offers **Basic** (`EUR 0` free), **Plus** (`EUR 14.99` China collision & total-loss claims + policy dates), and **Pro** (`EUR 19.99` SOH %, cycle count, DC fast-charge ratio), with a full cash refund if mainland China claims records cannot be retrieved after a final check.

* [Run Free L-VIN Precheck](https://www.sinoev.net/vin?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215)
* [Inspect Sample Report](https://www.sinoev.net/vin/sample/standard?utm_source=github_wiki&utm_campaign=vin_wmi_wiki_20261215)
* Remote MCP: `https://www.sinoev.net/api/vin/mcp` | [OpenAPI 3.1](https://www.sinoev.net/vin/openapi.json) | [`service.md`](https://www.sinoev.net/vin/en/service.md)
