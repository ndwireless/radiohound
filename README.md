# RadioHound Platform


More Info: https://wireless.nd.edu/research/radiohound-distributed-spectrum-sensing/

Documentation for connecting sensors and the scan data format is in [docs/](docs/README.md).

## Scripts

### `scripts/radiohound.py`

A Python module that gives experimenters a simple, synchronous interface to
RadioHound sensor nodes through the RadioHound HTTP API
(`radiohound2.ee.nd.edu`). It
covers zero-span and band scans, raw time-domain captures, and sweeps stepped
by the server or by the node.

**Units:** request frequencies (`freq`, `span`, `fmin`, `fmax`) are in **MHz**.
`rbw` and every result (`.frequencies`, `metadata`, `center_frequency`) are in
**Hz**. A request frequency above 1e5 (100 GHz in MHz) raises `ValueError`
before anything is sent, since it is almost certainly a value in Hz by mistake
(`freq=915e6` instead of `915`).

**Requirements:** `numpy` and `requests`. To use the module, your script only
needs to be able to import `radiohound.py`: put the file in the same folder as
your script, or in any folder on your `PYTHONPATH`.

| Function | Returns |
|---|---|
| `scan()` | one periodogram (`ScanResult`): zero-span (`freq`), `freq` + `span`, or `fmin` + `fmax` |
| `raw()` | time-domain samples (`RawResult`) |
| `sweep()` | a band, streamed window by window (`stepping="server"`, default) or node-stitched (`stepping="node"`) |
| `join_windows()` | sweep windows joined into one `(frequencies, data)` pair of arrays |
| `get_node()`, `is_online()`, `nodestats()` | node status and sensor capabilities |

#### Examples

```python
import numpy as np
import requests
import radiohound

MAC = "XXXXXXXXXXXX"   # your node's MAC address: 12 hex digits, no colons
```

**Check the node before an experiment**
```python
if not radiohound.is_online(MAC):
    raise SystemExit("node is offline")
```

**Quick look at one frequency (zero-span, the node's native window)**
```python
r = radiohound.scan(MAC, freq=915)              # MHz; window width depends on the node
dbm = 10 * np.log10(r.data) + 30     # data is watts per bin -> dBm
peak = dbm.argmax()
print(r.data.size, "bins from", r.frequencies[0] / 1e6, "to", r.frequencies[-1] / 1e6, "MHz")
print("max", dbm[peak], "dBm at", r.frequencies[peak] / 1e6, "MHz")
```

**One spectrum of a whole band, stitched on the node**
```python
r = radiohound.scan(MAC, fmin=902, fmax=928, timeout=20)   # or freq=915, span=26
print(r.data.size, "bins from", r.metadata["fmin"], "to", r.metadata["fmax"])   # Hz
```

**Raw time-domain capture, saved for offline processing**
```python
cap = radiohound.raw(MAC, freq=915, n_samples=65536)
np.save("capture_915MHz.npy", cap.samples)
print(cap.sample_rate, cap.metadata["capture_duration_s"])
```

**Streaming sweep: watch windows as they arrive, stop early when a signal shows up**
```python
threshold_w = 1e-9
for w in radiohound.sweep(MAC, fmin=2400, fmax=2500, doBlock=False):
    print(f"{w.frequencies[0] / 1e6:.1f}-{w.frequencies[-1] / 1e6:.1f} MHz, max {w.data.max():.2e} W")
    if w.data.max() > threshold_w:
        print("signal near", w.frequencies[w.data.argmax()] / 1e6, "MHz")
        break                        # closes the connection, which stops the sweep
```

**Full sweep, joined into one spectrum (or stitched on the node)**
```python
result = radiohound.sweep(MAC, fmin=4400, fmax=4448)        # warns if any window failed
print("complete:", result.complete, "windows:", len(result))
freqs, power = radiohound.join_windows(result)

r = radiohound.sweep(MAC, fmin=4400, fmax=4448, stepping="node", timeout=20)   # faster, one ScanResult
```

**Long unattended runs: tag measurements with `batch` and handle errors**
```python
results = {}
for batch, gain in enumerate([0, 3, 6, 9]):
    try:
        results[gain] = radiohound.sweep(MAC, fmin=400, fmax=1700, gain=gain, batch=batch, strict=True)
    except radiohound.SweepIncomplete as e:
        print("sweep stopped early:", e.error)
        results[gain] = e.results     # keep what was captured
    except requests.exceptions.HTTPError as e:
        print("API error:", e)        # 404 unknown node, 504 node didn't answer, 422 bad params
```
Each result echoes its tag back as `.batch`.

#### Server vs. node stepping

The node does the scanning and FFT in both modes. `stepping` picks who
moves it from window to window:

| | `stepping="server"` (default) | `stepping="node"` |
|---|---|---|
| Returns | one result per window, live with `doBlock=False` | one stitched `ScanResult` |
| `timeout` covers | each window | the whole band |
| On failure | keeps earlier windows and warns; raises if `strict=True` | `HTTPError` (504), no data |
| `doBlock`, `strict` | apply | ignored |
| Best for | live plots, stopping early, long runs | speed |

#### Notes

- `timeout` is in whole seconds. For `scan()` and `sweep(stepping="node")` it
  covers the whole request, so raise it for wide bands.
- A server-stepped sweep stops at the first failed window and keeps the
  earlier ones. By default you get a warning and a partial result
  (`result.complete` is `False`); `strict=True` raises `SweepIncomplete`
  instead.
- The node rejects bad requests, such as an out-of-range frequency or a bad
  `n_samples`. Those rejections arrive as a 504, the same as a node that
  didn't answer.

### Other scripts

- `get_archive_data.py` downloads archived scans for a node (MAC address) or
  an experiment (`experiment_NNNN`) over a UTC date range. It saves each scan
  as a JSON file in `output/`. You need to be on the Notre Dame network or
  have firewall access.
- `parse_scan.py` decodes one downloaded scan file and prints the power in dBm
  and the peak frequency. It pairs with `get_archive_data.py` for archived
  data, while `radiohound.py` handles live requests.

Problems and suggestions should be reported via the Issues link above.
