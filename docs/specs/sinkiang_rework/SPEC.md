# Sinkiang: New Age of Turks — Feature & Architecture Specification

## 1. Core Identity & Premise
**Sinkiang: New Age of Turks** transforms Sinkiang (`SIK`) into a full-scale, independent regional power experience for Hearts of Iron IV (1.19.*), fully compatible with both *No Compromise, No Surrender* (Khotan Ma `KHM` active) and DLC-free vanilla setups.

In January 1936, Governor (*Duban*) **Sheng Shicai** sits atop a fragile multi-ethnic frontier held together by Soviet guns, secret police, and temporary compromises with Uyghur, Kazakh, Kyrgyz, Hui, and Kumul elites. A living **Balance of Power** — *Urumqi Authority vs. Turkic-Islamic Resistance* — drives the opening 1936–1937 crisis and unlocks five distinct, deeply diverging political destinies alongside shared industrial, military, and Central Asian expansion systems.

---

## 2. Opening Mechanic: Balance of Power (`SIK_sinkiang_power_balance`)
- **Left Side (`SIK_bop_sheng_side`):** *Sheng Shicai & Urumqi Apparatus* — strengthens central control, NKVD/Soviet aid, factory output, and political power, but raises local resistance and lowers manpower mobilization from non-Han populations.
- **Right Side (`SIK_bop_turkic_side`):** *Turkic-Islamic Frontier Coalition* — strengthens recruitable population, core defense, cavalry/mountaineer combat, and local legitimacy, while eroding Sheng's administrative grip.
- **Crisis Interaction:** Decisions, timed missions (securing Hami/Kumul, negotiating with Kashgar/Khotan, managing Soviet oil/mineral concessions), and the 1936–1937 Crisis Event Chain (`sik_rework.1` – `sik_rework.12`) push the Balance of Power and determine whether Sheng retains power, pivots, or is overthrown peacefully or by uprising.

---

## 3. Five Major Political Paths (Independent Focus Tree: `SIK_new_age_focus_tree`)

### Path A: East Turkestan Republic & Pan-Turkic Awakening (Democratic / Nationalist-Turkist)
- **Key Historical Leaders:** **İsa Yusuf Alptekin** (Democratic / National-Reformist Republic) & **Mehmet Emin Buğra** (Pan-Turkic / Jadidist-Nationalist) & **Osman Batur** (Altay Kazakh Hero / General & Militant Path).
- **Arc:** Overthrow Sheng Shicai → Proclaim the **Second East Turkestan Republic** (`SIK_east_turkestan_republic` cosmetic tag) → Unify Kumul, Kashgar, Altay, and Khotan → Modernize with Jadidist universities, Silk Road industry, and steppe motorized/cavalry corps → Forge **Greater Turkestan** (`SIK_greater_turkestan`) across Soviet Central Asia → Ultimate late-game ambition: **Turan / Grand Turkic Union** (`SIK_turan_union`) with cores/claims across Turkestan, Azerbaijan, Anatolia/Caucasus, and Volga-Ural.

### Path B: Islamic Emirate / Jadidist-Traditionalist Coalition (Non-Aligned / Fascist-Revivalist)
- **Key Historical Leaders:** **Hoca Niyaz Hacı** (Kumul Revolutionary Leader), **Sabit Damolla** (First ETR Prime Minister), **Yolbars Han** (Kumul Tiger / Monarchist-Warlord), **Alihan Töre** (Ili Islamic Scholar-President).
- **Arc:** Rally the Kumul and Kashgar/Khotan factions (including diplomatic unification or war with `KHM` if NCNS is active) → Choose between the **Islamic Republic of East Turkestan** (`SIK_islamic_etr` — Alihan Töre / Sabit Damolla) or the **Kumul-Chagatai Khanate Restoration** (`SIK_chagatai_khanate` — Yolbars Han) → Mobilize frontier Ghazis/Mujahideen & desert cavalry → Expand into Central Asia, Afghanistan/Pamir corridor, and Northern India/Qinghai.

### Path C: Sheng Shicai's Red Frontier & Soviet Integration (Communist / Stalinist)
- **Key Historical Leaders:** **Sheng Shicai**, **Garegin Apresov**, **Sheng Shiqi**, **Ishaq Musonov**.
- **Arc:** Crush the Turkic-Islamic opposition in the BOP → Deepen the Six Great Policies → Establish `Xinjiangneft` and Dushanzi oil/mining complexes with Soviet investment → Choose between **Autonomous Soviet Republic of Sinkiang** (join Comintern, massive Soviet lend-lease & industrial tech) or **Red Sovereign of Inner Asia** (independent Communist power seizing Mongolia, Tannu Tuva, and Northern China).

### Path D: Kuomintang Pivot & Nationalist Frontier (Non-Aligned / Chinese)
- **Key Historical Leaders:** **Sheng Shicai** (KMT Pivot), **Zhang Zhizhong** / **Wu Zhongxin**.
- **Arc:** Break with Moscow (historical 1942 pivot made playable early) → Reconcile with Nanjing (`CHI`) → Purge pro-Soviet cadres → Become the western arsenal and anti-Japanese bastion of China, or claim leadership of the Northwest (*Xibei San Ma*, *Khotan Ma*, *Qinghai*) to rival Nanjing itself.

### Path E: Independent Warlord Hegemony ("King of Sinkiang")
- **Key Historical Leaders:** **Sheng Shicai** (*Duban* / Sovereign) or **Yolbars Han** (Pragmatic Warlord).
- **Arc:** Play Moscow, Nanjing, and Tokyo against one another → Maintain ironclad neutrality while exploiting foreign concessions → Build the **Taklamakan Fortress Economy** → Strike opportunistically when China or the USSR bleeds.

---

## 4. Shared Structural Branches
1. **Silk Road Economic & Industrial Tree:**
   - Urumqi Industrial Core, Dushanzi Oil Fields, Karamay Petroleum Survey, Tarim Basin Irrigation, Altay Mining Syndicate (chromium/tungsten/aluminium/steel), Trans-Xinjiang Railway & Supply Hubs.
2. **Frontier Military Tree:**
   - Reform the *Juntuán* militias → Fork between **Steppe Mobility Doctrine** (Cavalry/Motorized/Desert-Mountain warfare, Osman Batur's Altay Riders) and **Soviet/Modern Mechanized Doctrine** (Artillery, Armor, Airforce at Urumqi Airbase).
3. **Regional & Formable Decisions (`SIK_turkestan_decisions_category`):**
   - **Balance of Power Decisions:** Concession management, Kumul autonomy talks, Kashgar garrison deployments, Altay tribal pacts.
   - **Khotan / Kumul Integration:** Works seamlessly whether `KHM` exists (NCNS DLC) or not (non-DLC).
   - **Formable Nations:**
     - *East Turkestan Republic* (`SIK_east_turkestan_republic`)
     - *Islamic Republic of East Turkestan* (`SIK_islamic_etr`)
     - *Neo-Chagatai / Kumul Khanate* (`SIK_chagatai_khanate`)
     - *Greater Turkestan* (`SIK_greater_turkestan`) — cores all Central Asian states (Kazakhstan, Uzbekistan, Kyrgyzstan, Tajikistan, Turkmenistan)
     - *Grand Union of Turan* (`SIK_turan_union`) — expands core/claim horizon to Azerbaijan, Turkey/Anatolia, Volga-Ural, Tuva, Altay.

---

## 5. Historical Characters & Custom HOI4-Style Portraits
All new major historical figures will receive custom HOI4-style painted portraits (`156x210` DDS in `gfx/leaders/SIK/` and `interface/SIK_portraits.gfx`):
- `SIK_isa_yusuf_alptekin` — İsa Yusuf Alptekin (Country Leader + Political Advisor)
- `SIK_mehmet_emin_bugra` — Mehmet Emin Buğra (Country Leader + Political Advisor)
- `SIK_osman_batur` — Osman Batur (Field Marshal / Corps Commander + Country Leader option)
- `SIK_hoca_niyaz_haci` — Hoca Niyaz Hacı (Country Leader + Corps Commander)
- `SIK_sabit_damolla` — Sabit Damolla (Country Leader + Political Advisor)
- `SIK_alihan_tore` — Alihan Töre (Country Leader + Political Advisor)
- `SIK_yol_bars` — Yolbars Han (upgraded with Country Leader + Corps Commander + Army Chief roles and custom portrait)

---

## 6. State & Map Enhancements (High Compatibility — Vanilla Borders Preserved)
Without altering map geometry (ensuring maximum compatibility with other mods and vanilla saves), we enhance the 7 Sinkiang states (`617`, `618`, `619`, `760`, `1042`, `287`, `759`) with:
- Richer historical Victory Points (Urumqi, Kashgar, Yining/Ghulja, Aksu, Hami/Kumul, Hotan, Altay/Sharasume, Karamay, Turfan).
- Realistic resource deposits (oil in Dzungaria/Karamay `618` and Urumqi `617`, tungsten/chromium/steel in Altay `618` & Yarkand `619`, aluminium in `619`).
- Balanced starting factories and infrastructure so Sinkiang is playable as a rising regional power while keeping early-game frontier grit.
- Dynamic state modifiers (`SIK_state_silk_road_hub`, `SIK_state_altay_mines`, `SIK_state_turkic_awakening`) unlocked via focuses/decisions.

---

## 7. Localisation & Validation Contract
- Full **English (`localisation/english/`)** and **Turkish (`localisation/turkish/`)** UTF-8-BOM YAML localisation (`l_english:` and `l_turkish:`), strictly adhering to `key: "Text"` format (one leading ASCII space, no version suffix).
- Every script and localisation file validated via `hoi4-modder` MCP (`validate_syntax`, `get_mod_index`).
