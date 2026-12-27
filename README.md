![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Water Heater Verdict

**Live:** https://thebullbrew.github.io/water-heater-verdict/

Tank vs tankless vs heat-pump water heater, judged on the full cost over your hold — not the sticker.

## What it does
Enter your household size, fuel prices, hold period and installed quotes. It prices all three roads in NPV: upfront (net of rebate), annual energy from real heat load and efficiency, maintenance, and a replacement when a unit's life ends inside your hold. Gives a seal verdict, the gap to the next road, a break-even gas-price solver for tankless vs tank, a gas-price sensitivity table, 4 presets, saveable cases and a copy summary.

## The method
Daily load scales with people (~17 gal/person/day). Energy = gallons × 8.33 × 70°F rise ÷ efficiency, priced at your fuel. Tank UEF 0.60, tankless 0.90, heat-pump COP 3.3. Lives: tank 10 yrs, tankless 20, heat-pump 13. An old, never-inspected heater triggers INSPECT FIRST.

## Run it
Open `docs/index.html` in any browser, or visit the live link. Works offline as a PWA. No backend, no accounts, data stays in your browser.

Dark aesthetic variation 12 (Copper Ledger).
