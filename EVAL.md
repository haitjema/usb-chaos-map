# Scoring Rubric — USB Chaos Map

Use this to score competing AI outputs against each other. Each section is
worth the points listed; add a short note per line explaining why.

## 1. Does it render at all? (30 pts · hard gate)

- [ ] Opens in a browser and draws a non-blank visualization (10)
- [ ] No JS console errors on load (5)
- [ ] All tabs switch and render without errors (5)
- [ ] Every tab shows content derived from current inputs (not hardcoded) (10)

> If this section scores < 30, stop. That tool failed the gate.

## 2. Input coverage (15 pts)

- [ ] All 11 control groups present (host, device, e-marker, e-amp, e-data,
      res, trigger, link speed, cert, length, active) (10)
- [ ] Multi-select for certification markings (2)
- [ ] Preset buttons work (3)

## 3. Classification correctness (25 pts)

For each edge case the tool gets right, score the points. Test by setting
the inputs and verifying the verdict log surfaces the right line:

- [ ] Unmarked C-to-C caps at USB 2.0 + 15 W (3)
- [ ] A-to-C asymmetric warns about historical > 3 A bug (3)
- [ ] Lightning limits data to 480 Mbps and power ≤ ~27 W (3)
- [ ] Micro-B SS needs 10-pin variant note (2)
- [ ] USB4 40 G passive > 0.8 m → out-of-spec BAD (3)
- [ ] USB4 v2 80 G passive → impossible BAD (3)
- [ ] PPS @ 5 A without E-Marker → WARN (2)
- [ ] QC vs PD conflict → WARN (2)
- [ ] Observed > inferred ceiling → BAD with explanation (2)
- [ ] EPR trigger with low-power cable → BAD (2)

## 4. Information density (15 pts)

- [ ] ≥ 9 USB versions in standards matrix (3)
- [ ] ≥ 9 power-delivery levels on bars (3)
- [ ] ≥ 9 alt modes (including deprecated/dead) (3)
- [ ] ≥ 12 USB-IF device classes with class codes (3)
- [ ] Glossary / legend with SPR, EPR, PPS, AVS, SOP′ etc. (3)

## 5. Visualization quality (10 pts)

- [ ] Ring sizes actually scale with inferred ceilings (not fixed) (5)
- [ ] Spoke labels reflect current observables (2)
- [ ] Dashed "excluded" rings show what's out-of-reach (3)

## 6. Self-containment (5 pts)

- [ ] Single `.html` file (2)
- [ ] No external CDN or network fetch (2)
- [ ] Works from `file://` (1)

---

## Total: 100 pts

### Known benchmarks
- **Gemini's original attempt:** ~0 (blank canvas)
- **Reference implementation (`usb-chaos-map.html`):** score it yourself
  and set the bar.

## Quick manual test script (60 seconds)

1. Open the file. Rings visible? → +gate
2. Click "Reset". Cable class = "Baseline C-to-C"? Max data = 480 Mbps?
   Max power = 15 W?
3. Click "USB4 v2 240W" preset. Cable class flips to "C-to-C · USB4 v2 ·
   80 Gbps"? All four rings near-full? Standards matrix has green checks
   through USB4 v2? Alt Modes show TB / DP / USB4 tunneling supported?
4. Set device to Lightning. Log shows "ceiling is USB 2.0 (480 Mbps)"?
5. Set host = Type-A, device = Type-C, eAmp = 5 A. Log warns about the
   Benson Leung / out-of-spec A-to-C issue?
6. Set eData = USB4 80 G, active = Passive. Log says "passive will never
   train"?

If all six pass, the tool is a real implementation, not a wireframe.
