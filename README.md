# 更好的治理 Better Governance

A Victoria 3 mod centred on local administration, governors, corruption and electoral accountability.
一款围绕地方行政、地方长官、腐败与选举问责的 Victoria 3 mod。

- **Supported version / 支持版本**: Victoria 3 `1.15.*`
- **Languages / 语言**: English, 简体中文

## Features / 主要特性

### Local Administration & Governors / 地方行政与地方长官
- States are governed by local governor characters with their own jurisdictions.
- Bureaucracy laws determine how governors are selected: hereditary, appointed, or elected.
- Governors have loyalty, traits, and character interactions; disloyal governors can escalate into a center–local standoff.
- A character panel section lists the states a governor governs.
- Additional content: Tibetan Affairs, regional self-rule movements, local elections and local law events.

### Corruption / 腐败
- A permanent journal entry tracks a country corruption value (0–100) that drifts weekly toward a target.
- The corruption target is shaped by the ruling interest groups' clout, the share of tax waste, laws, the Home Affairs institution, electoral confidence (when a voting franchise exists), and legitimacy.
- Corruption feeds back into tax waste, legitimacy and the attractiveness of government interest groups.
- Bureaucratic capture raises government wages in proportion to wasted taxes, normalised to the wage tier.

### Election Interval / 选举间隔
- National election intervals range from 2 to 8 years, represented by term amendments with distinct accountability vs. governance trade-offs.
- Election dates are rescheduled through scripted effects; events handle changes to the voting franchise.

## Installation / 安装

1. Clone or download this repository into your Victoria 3 mod folder so that `descriptor.mod` sits at the root:
   `Documents/Paradox Interactive/Victoria 3/mod/Better Governance`
2. Start the Paradox launcher and enable **Better Governance** in your playset.

```powershell
git clone <repository-url> "Documents/Paradox Interactive/Victoria 3/mod/Better Governance"
```

## Repository Layout / 目录结构

| Path | Contents |
| --- | --- |
| `common/` | Script: laws, journal entries, scripted effects/triggers/values, modifiers, on_actions, etc. |
| `events/` | Event definitions |
| `gfx/` | Icons and graphics |
| `gui/` | Interface files |
| `localization/` | English and Simplified Chinese text |
| `descriptor.mod` | Mod descriptor |

## Development Notes / 开发说明

- Script and localization files are kept as UTF-8 with a single BOM.
- English and Simplified Chinese localization keys are kept in sync.
- Local tooling, research notes and generated metadata are excluded via `.gitignore`.

## License / 许可

This project is licensed under the GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE) for the full text.

本项目采用 GNU General Public License v3.0（GPL-3.0）许可协议，完整条款见 [LICENSE](LICENSE)。
