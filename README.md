# HidSpec — verified public research artifact

Download the complete code and experimental data from [Release v2-20261203](https://github.com/HinaSumiko6/HidSpec/releases/tag/v2-20261203).

This repository distributes the reviewed artifact as a ZIP release attachment. The archive contains all **22,084 files** from the verified v2 release. Manuscripts and private audit records are not included.

Archive: `HidSpec_public_20261203_v2.zip`  
SHA-256: `5bdd8ffacedffe111768c03a535860685784601c5382b904a664560864baf91e`

After extraction, read the archive's README and `KNOWN_ISSUES.md` (or `KNOWN_ISSUES.zh-CN.md`). The artifact preserves the historical implementation and documents five known issues.

From the extracted artifact directory, run:

```text
python -B public_verify.py .
```

All 78 offline consistency and integrity checks passed before upload. These checks make no model requests and are not a complete functional re-audit.
