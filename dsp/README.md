# Halden 6 sound engine (Faust)

`halden6.dsp` holds the synth voice and the effect after the voices. It is
written in [Faust](https://faust.grame.fr) and built from blocks of the Faust
standard libraries. The filter and the envelope are written out in the file.

The voice has oscillators, PWM, sub, noise, a Juno-60 style 4-pole filter, an
envelope and an LFO. The effect has an HPF, the Juno-60 chorus, output gain and
a peak limiter.

| File | What it is |
|---|---|
| `halden6.dsp` | The voice, plus the effect after the voices. Edit this to change the sound. |
| `halden6-dsp.js` | Generated: the compiled WebAssembly, embedded so `index.html` works from disk. |
| `build.mjs` | Compiles `halden6.dsp` and refreshes `halden6-dsp.js` and `../vendor/faustwasm.js`. |

## Rebuild after editing `halden6.dsp`

Run these from the repository root, in this order. `../CLAUDE.md` lists the
same steps and says CI fails if one is skipped.

```
cd dsp && npm ci && npm run build && cd ..                  # web engine (dsp/halden6-dsp.js)
FAUST=/path/to/faust node plugin/tools/generate.mjs --dsp   # plugin C++ (needs Faust 2.88.0)
node plugin/tools/generate.mjs --check                      # generated files up to date
node plugin/tools/check.mjs                                 # web vs plugin: mappings, sound, arp
```

`npm ci` installs the pinned `@grame/faustwasm`. No Linux package has Faust
2.88.0; `../CLAUDE.md` shows how to build it.

## Where the values come from

Levels, curves and resonance are fitted to recordings of a real Juno-60 from
[Andy Harman's Juno60 analysis](https://github.com/pendragon-andyh/Juno60).
The filter's input share in the resonance path and the chorus filters come
from the Juno-60 circuit. `../THIRD-PARTY.md` lists the sources.

## The VST3 plugin

The same `halden6.dsp` compiles to C++ with the Faust compiler (`faust -lang cpp`).
The JUCE VST3 plugin for Ableton Live in `../plugin/` runs that C++, while the
web version keeps using the WebAssembly build. Both builds share this one file.
The generated C++ is committed as `Halden6Voice.h` and `Halden6Effect.h` in
`../plugin/Source/generated/`. See [../plugin/README.md](../plugin/README.md)
and [../docs/plugin-plan.md](../docs/plugin-plan.md).

## Licences

- Faust libraries used here: STK-4.3 (MIT-style) and MIT.
- Juno-60 measurements: Andy Harman's Juno60 analysis, MIT, see `../vendor/juno60-analysis-LICENSE.txt`.
- Juno-60 chorus: ported from [junologue-chorus](https://github.com/peterall/junologue-chorus) by Peter Allwin, MIT, see `../vendor/junologue-chorus-LICENSE.txt`.
- faustwasm runtime (`../vendor/faustwasm.js`): LGPL-2.1, see `../vendor/faustwasm-COPYING.txt`.
