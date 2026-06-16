# Strategic Analysis of Superconducting Cable Technologies: Future Infrastructure for an Electrified Society

The energy sector in Europe and globally is transforming. We are moving from a centralized, fossil-fuel system to a decentralized network powered by wind and solar energy. At the same time, the demand for electricity is growing exponentially due to electric vehicles, electric heating, large-scale Power-to-X (PtX) facilities, and power-hungry artificial intelligence (AI) data centers.

In Denmark alone, total electricity consumption is expected to multiply by five (a 500% increase) by 2050. This creates major bottlenecks in the power grid. Traditionally, we solve this by building massive overhead power lines or burying thick copper and aluminum cables. However, these traditional methods are hitting technical limits, costing too much, and facing massive public pushback from local communities who do not want their landscapes ruined.

High-Temperature Superconducting (HTS) cables offer a game-changing solution. When cooled below a certain temperature, these materials lose all electrical resistance. This allows them to transmit gigawatts of power with a current density up to 10 times higher than copper. HTS cables deliver massive energy with very little power loss, leak zero heat into the soil, emit no external magnetic fields, and take up very little physical space.

This report analyzes superconducting cables from a Danish and European perspective, covering technology readiness, grid bottlenecks, AC vs. DC challenges, data center needs, and the geopolitical risks of relying on rare earth metals.

---

## Technology Readiness and Global Innovation

Superconductivity has been known for a century, but the discovery of High-Temperature Superconductors (HTS) in the 1980s made it useful for power grids. "High temperature" actually means very cold: they operate at around 77 Kelvin (-196 °C), which allows the use of liquid nitrogen—a cheap, safe, and easily available coolant.

### Current Technology Readiness Levels (TRL)

* **Medium Voltage (MV) Cables for Cities:** Rated at TRL 7 to 8. These are used for short distances (1 to 3 kilometers) in crowded cities. The cooling system is simple because liquid nitrogen can be pumped from just one cooling station.
* **High Voltage (HV) Cables for Long Distances:** Rated at TRL 3 to 5. Pumping coolant over hundreds of kilometers requires complex intermediate cooling stations and pumps, which adds reliability risks. Global research is pushing to get this to TRL 7.

### Major Pilot Projects

* **Amager, Denmark (2001):** NKT installed a 30-meter, 30 kV HTS cable, providing early real-world data.
* **AmpaCity in Essen, Germany (2014-2021):** A 1-kilometer, 10 kV, 40 MVA cable successfully replaced a 110 kV conventional line, proving urban reliability.
* **Shanghai and Shenzhen, China (2021):** Large-scale projects using nearly 300 kilometers of superconducting tape were completed to fix capacity issues in these mega-cities.
* **SuperLink in Munich, Germany:** The world's most ambitious project, led by NKT and Stadtwerke München. It is a planned 15-kilometer, 110 kV system carrying 500 MW from the Menzing substation to the Sendling district. A full-scale prototype was energized in October 2024, with testing running until Q2 of 2025.
* **CoSCaRES (Denmark):** NKT, DTU, and PowerLabDK are testing systems up to 150 kV to achieve TRL 8.
* **SCARLET (Europe):** A consortium of 15 partners (including France's Nexans) aiming to manufacture gigawatt-scale cables by 2027, primarily for offshore wind.

**Key Global Companies**
The market is highly consolidated. The top five producers control over 95% of the market.

* **Europe:** NKT (Denmark) and Nexans (France) are the leaders. Nexans leads the SupraMarine submarine cable project.
* **Asia:** Dominated by Japanese and Korean companies like Sumitomo Electric Industries, Furukawa Electric, Fujikura, and SuNam.
* **Material Suppliers & Startups:** AMSC (USA) makes the superconducting tapes. VEIR (USA, backed by Microsoft) focuses on data centers. SuperNode (Ireland) optimizes thermal cooling for underwater DC lines. SUBRA (Denmark) spins superconductors into bundled wires instead of flat tapes to allow endless manufacturing lengths. Research is backed by DTU, KIT, and RIFS.

---

## Comparison of Superconducting Materials

| Material Type | Critical Temp (Tc) | Manufacturing & Traits | Pros & Cons |
| :--- | :--- | :--- | :--- |
| **1st Gen HTS (BSCCO)** | ~110 K (Liquid Nitrogen at 77 K) | "Powder-in-Tube" (PIT) method. Ceramic powder packed in silver tubes, flattened, and heated. | Pros: Flexible due to silver; proven tech. Cons: Extremely expensive; loses performance in strong magnetic fields. |
| **2nd Gen HTS (REBCO / YBCO)** | ~90 K (Liquid Nitrogen at 77 K) | "Coated conductors." Crystal layers put on a strong metal tape (like Hastelloy) in a vacuum. | Pros: Excellent current density in magnetic fields; very strong; the modern commercial standard. Cons: Very complex to make; reliant on rare earth metals like Yttrium. |
| **Medium-Temp (MTS) MgB2** | ~39 K (Liquid Hydrogen/Neon at 20-30 K) | PIT method. Made as round, multi-strand wires inside copper. | Pros: Much cheaper ($10/m vs $50/m for YBCO); no rare earths needed; round shape lowers AC power losses. Cons: Requires liquid hydrogen, adding significant safety rules and higher cooling costs. |

---

## Grid Bottlenecks in Denmark and Europe

Europe's power grid cannot keep up with green energy growth. The think tank Ember warns that a lack of grid capacity could block 205 GW of solar energy in Europe by 2030. Power demand is skyrocketing due to electric cars, heat pumps, PtX (estimated at 26 GW in Denmark by 2050), and AI data centers.

**Energinet's Long-Term Development Plan 2024 (LUP24)**
Energinet predicts Danish electricity use will grow 5x by 2050. Their infrastructure plan outlines:

* Offshore wind capacity will quadruple to 12 GW by 2030, and hit 37 GW by 2050.
* New hybrid energy islands will be built: Bornholm Energy Island (3 GW) and a North Sea island (up to 10 GW).
* Around 2,700 kilometers of new high-voltage grids are needed by 2030, plus 3,000 to 4,000 kilometers more by 2050. Key 400 kV routes include Ferslev–Trige, Ferslev–Tjele, Hovegård–Ørslevvester, and a 30-kilometer 220 kV cable from Idomlund to the Thor wind farm.
* Between 1,000 and 2,000 kilometers of existing overhead lines must be permanently dismantled due to environmental concerns.
* Conventional underground XLPE cables require 10-meter wide safety corridors to stop the heat from drying out the soil. HTS cables solve this spacing and heat issue.

---

## Direct Current (DC) vs. Alternating Current (AC)

**The DC Advantage:**
Superconductors are perfect for Direct Current (DC). DC creates absolutely zero electrical resistance (Joule heating) in an HTS cable. The only energy lost goes to running the cooling pumps. This makes DC ideal for massive offshore wind farms.

**The DC Problem (Converters):**
Because the existing grid uses Alternating Current (AC), a DC cable needs massive Voltage Source Converters (VSC) at both ends. These converters are wildly expensive and lose 1.5% to 3% of the power per station. Therefore, short DC lines are simply too expensive to build.

### EPRI Cost & Loss Comparison (5 GW over 1,500 miles / 2,400 km)

| Parameters | Conventional AC (765 kV) | Conventional HVDC (+/- 800 kV) | HTS DC (100 kV)* | HTS DC (200 kV)* | HTS DC (400 kV)* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Converter/Station Cost** | $2,300 million | $940 million | $750 million | $750 million | $750 million |
| **Cable Cost (per mile)** | $5.2 million | $3.6 million | $14.5 million | $9.8 million | $7.4 million |
| **Total Line Cost** | $7,800 million | $5,400 million | $22,000 million | $15,000 million | $11,000 million |
| **Total Project Cost** | $10,000 million | $6,300 million | $23,000 million | $15,000 million | $12,000 million |
| **Transmission Loss** | 13.3 % | 12.7 % | 5.0 % | 5.0 % | 5.0 % |
| **Power Lost** | 665 MW | 635 MW | 250 MW | 250 MW | 250 MW |
| **Cost of Lost Energy** | $1,000 million | $950 million | $380 million | $380 million | $380 million |

*(Note: HTS DC cable costs assume a wire price of $50/kA-m. If the price drops to $20/kA-m, cable costs will halve).* Over 40 years, dropping power loss from 13% to 5% easily pays off the massive initial construction cost.

**Urban AC Cables:**
To skip the expensive converters, the industry uses AC superconducting cables in cities (like the Munich SuperLink). However, AC power creates internal heat inside the cable. The cooling systems can handle this heat for up to about 15 kilometers before needing underground pump stations.

---

## Data Centers: The Ultimate Use Case

Private data centers will likely drive this technology faster than public power grids. AI and cloud computing require massive amounts of energy.

* Ember estimates European data center power use will jump from 72 TWh today, to 168 TWh in 2030, and hit 236 TWh in 2035 (a 150% increase in 10 years).
* In Denmark, Sweden, and Norway, data center usage will triple by 2030. Denmark's usage alone will multiply by five.
* Tech giants like Microsoft are building campuses needing 1+ GW of power.
* Inside a data center, power moves at low voltages (480 V or 600 V). Pushing 100 MW at this voltage creates an extreme current of 6 kA to 10 kA.
* Copper cables would take up too much room and create massive heat, stressing the cooling systems. A single HTS cable under 25 cm wide can carry this power with zero heat loss.

**Protection via SFCL Technology:**
Data centers require 99.999% uptime. Superconductors act as a Superconducting Fault Current Limiter (SFCL). If a massive short circuit happens (e.g., a 50 kA spike), the cable instantly warms up slightly and loses its superconductivity in milliseconds. It turns into a high-resistance barrier that chokes the power surge, protecting billions of dollars of servers without shutting down the grid.

---

## Geopolitics: China and Rare Earth Elements

The biggest weakness of 2G HTS (REBCO) cables is geopolitics. They require rare earth elements like Yttrium, Gadolinium, and Samarium.

* China mines 60% of these minerals globally and controls over 90% of the processing capacity.
* **Export Control Law (2020):** On April 4, 2025, China's "Announcement No. 18" demanded export licenses for seven rare earths, including Yttrium.
* US imports of Chinese Yttrium instantly crashed by 95% (from 333 tons to 17 tons). Prices skyrocketed by 4,400%, jumping from under $8/kg in 2024 to $270/kg in late 2025.
* In October 2025, China added the "Foreign Direct Product Rule" (FDPR), meaning any product globally containing even 0.1% of Chinese rare earths requires a license. This rule is paused until the end of 2026, but it hangs over the industry.

**The Irony:**
Superconductors could actually *save* rare earth metals overall. A conventional 15 MW offshore wind turbine uses over 1 ton of Neodymium/Dysprosium magnets (about 100 kilos per MW). If the turbine used superconducting generators instead, it would need less than 100 grams per MW.

---

## Conventional Alternatives and Grid Operator Fear

Superconductors compete with:

* **ACCC (Advanced Overhead Lines):** Can carry more power without sagging, but people hate looking at them.
* **HVDC XLPE Cables:** The standard, trusted underground cable, but suffers power loss over distance and requires huge trenches.
* **GIL (Gas-Insulated Lines):** Bulky and uses gases the EU is phasing out.

**The SuedLink Paradox:**
SuedLink is a planned 800-kilometer underground HVDC power corridor in Germany. A 2021 study by RIFS and Consentec proved that using superconducting cables would save EUR 1.4 billion on construction compared to the planned 525 kV XLPE design, while saving even more on energy losses. Yet, the grid operators (TenneT and TransnetBW) chose XLPE. This is "Death by pilot risk." Because the technology lacks official global standards from groups like CIGRE and IEC, operators are too afraid of being blamed for blackouts if the 800-kilometer cooling system fails.

---

## Public Pushback (NIMBY) and the Timeline

Public protests are the strongest driver for superconductors. The "Not In My Back Yard" (NIMBY) effect is halting Europe's green transition. Citizens demand that power lines go underground to protect property values, nature, and health.

In Denmark, the "Vestkystforbindelse" (a 400 kV line from Idomlund and Endrup to the German border) faced huge protests. Energinet was forced to study burying the cables. Their report proved that you cannot bury more than 15% (about 30 kilometers) of a 400 kV XLPE line without causing electrical noise and grid damage. Furthermore, fixing a broken overhead line takes 24 hours, while fixing a buried XLPE cable takes 14 days or more.

HTS cables solve this political nightmare. They can be buried easily, leak no heat to dry out farmland, and emit no magnetic fields. This cuts years off the approval process, easily justifying the cost of the cooling equipment.

**Timeline to Market:**
The technology has been developing for 35 years. The SCARLET program aims for TRL 8 gigawatt-scale by 2027. True global standardization and market dominance are expected within the next 5 to 15 years.

---

## Strategic Conclusion

The traditional method of building power grids is hitting a wall just as Denmark faces a 500% increase in electricity demand by 2050 for PtX and data centers. Copper cables and massive pylons are no longer viable in crowded areas.

For operators like Energinet, verified TRL 7-8 AC urban cables are the immediate solution for city bottlenecks. DC superconductors are the future for offshore energy islands because they remove the need for expensive offshore converter stations.

The main threat to cable manufacturers is the reliance on Chinese Yttrium (which saw 4,400% inflation during the 2025 crisis). Developing cables without rare earths, like MgB2, is the ultimate geopolitical insurance. Despite the grid operators' fear of new tech, the immense power needs of data centers and intense public hatred of overhead power lines will force the adoption of superconducting cables.
