---
layout: default
---

![Robust AE](assets/logo.png){:.logo}

- **Embedded firmware development.** Microcontrollers, FPGAs and IEC 61131-3.
- **Control system design.** Functional design specification and electrical design.
- **Control panel build.** To 61439.
  
```mermaid
---
config:
  theme: base
  fontFamily: "'IBM Plex Mono', monospace"
  themeVariables:
    edgeLabelBackground: "#1a1a1a"
  flowchart:
    padding: 6
    nodeSpacing: 10
    rankSpacing: 28
    wrappingWidth: 300
---
flowchart TB
    subgraph panel[" "]
        build["control panel build<br/><small style='color:#e1e1e1'>to 61439</small>"]
        subgraph system[" "]
            design["control system design<br/><small style='color:#e1e1e1'>functional design specification<br/>and electrical design</small>"]
            firmware["embedded firmware<br/>development<br/><small style='color:#e1e1e1'>microcontrollers, FPGAs<br/>and IEC 61131-3</small>"]
        end
    end
    product["your product"]

    build ~~~ design ~~~ firmware
    firmware act@-->|actuate| product
    product sense@-->|measure| firmware
    act@{ animate: true }
    sense@{ animate: true }

    style panel fill:#1a1a1a,stroke:#ff9528,stroke-width:2px
    style system fill:#1a1a1a,stroke:#ff45b4,stroke-width:2px
    style build fill:none,stroke:none,color:#ff9528
    style design fill:none,stroke:none,color:#ff45b4
    style firmware fill:#1a1a1a,stroke:#18b6ff,color:#18b6ff,stroke-width:2px
    style product fill:#1a1a1a,stroke:#e1e1e1,color:#e1e1e1,stroke-width:2px
    linkStyle 2,3 stroke:#1beb9e,color:#1beb9e,stroke-width:2px
```
{:.chart}

<span class="fuchsia">**Robust AE Ltd**</span> is run by me, [George Haworth](/cv)<span class="purple"></span>. I design and build control system hardware and embedded firmware for companies developing their own products. 

I've worked with product designers, green-tech startups, utility companies, and industrial clients, taking designs from conception through to a robust working product. My range of experience gives me a vantage point to spot problems between firmware, hardware and control panels that narrow specialists may miss.

Email [info@robust-ae.com](mailto:info@robust-ae.com) with a description of what you're building and what you need help with. If I can help, I will; if not, I might know someone who can. 

[What I'm working on now](/now/)

[github.com/ghaworth](https://github.com/ghaworth)

---

Robust AE Ltd, 8 Spencer Road, South Croydon, CR2 7EH. Registered in England, company no. 11269142. VAT GB 373106711.
