---
layout: default
permalink: /now/
---
# Now
*Updated 26th December 2026. Prague.*

Current client work:

- Working out safety interlock for Square Mile Farms grow unit; shunt-trip + contactor wired into heat alarm with volt-free
contacts. Contactor held in by heat alarm COM>NC, shunt-trip wired to NO. This achieves fail-safe wiring on heat alarm control curcuit + automaic power restoration in the event of a power cycle on supply. Oh yeah, and an on-delay timer before the shunt-trip
coil to debounce any momentary blips on the alarm contacts. 

```mermaid
flowchart TD
    BG["BG 32A MCB, existing"] --- Q1["Q1: new 40A 2-pole MCB<br/>with shunt trip"]
    Q1 --- L(["L after Q1"])

    %% Load
    L --- KM1A["KM1 contact, L pole"]
    KM1A --- LIGHTS["Grow lights<br/>32A commando"]
    LIGHTS --- KM1B["KM1 contact, N pole"]
    KM1B --- N(["N after Q1"])

    %% Alarm relay, fed through the 2A fuse
    L --- F1["F1: 2A fuse"]
    F1 --- COM
    subgraph BASE["Heat alarm and relay base"]
        COM(("COM"))
        NC(("NC"))
        NO(("NO"))
        COM ---|closed until alarm| NC
        COM -.-|closes on alarm| NO
    end

    %% Fail-safe path: holds KM1 in
    NC --- KM1["KM1 contactor coil"]
    KM1 --- N

    %% Manual reset path: trips Q1
    NO --- T1["T1 timer"]
    T1 --- N
    NO --- T1C["T1 contact<br/>closes after 1 s"]
    T1C --- ST["Q1 shunt trip coil"]
    ST --- N

    %% Alarm supply, on its own circuit
    MCB6["New 6A MCB"] ---|L and N| BASE

    classDef hold fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef trip fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    class NC,KM1,KM1A,KM1B hold
    class NO,T1,T1C,ST trip
```

Running alongside:

- Reading "The Craftsman" by Richard Sennett. Seems so far to be about doing a good job even if nobody is looking over your shoulder Vs instrumental motivations.
A bit like "Zen and the Art of Motorcycle Maintenance". I like it!
- Christmas in Prague with the family.
  

---
<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: false, theme: 'dark' });
  await mermaid.run({ querySelector: '.language-mermaid' });
</script>

