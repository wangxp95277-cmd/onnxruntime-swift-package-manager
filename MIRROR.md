# Mirror of microsoft/onnxruntime-swift-package-manager at 1.19.2

`https://github.com/microsoft/onnxruntime-swift-package-manager` started returning 404 in November 2026,
and its binaries used to be downloaded from `download.onnxruntime.ai`. This repository keeps version
1.19.2 buildable for projects that pin it.

Not affiliated with Microsoft. ONNX Runtime is MIT-licensed; see `LICENSE`.

## What is here

- Branch `alison-1.19.2`: Microsoft's history up to upstream commit
  `bbc428e168a0374eb7d0503cdb7c73fdc1d99751` ("Update to ORT 1.19.2. (#22)"), unmodified,
  plus one commit that only changes the two binary download URLs in `Package.swift` and adds this file.
- Tag `1.19.2` points to that commit.
- Release `1.19.2` holds the two binaries, byte-for-byte the files Microsoft published,
  restored from a local SwiftPM cache. The checksums in `Package.swift` are Microsoft's
  original values and were not changed, so SwiftPM refuses any file that differs:

| File | SHA-256 |
|---|---|
| `pod-archive-onnxruntime-c-1.19.2.zip` | `28787ee2f966a2c47eb293322c733c5dc4b5e3327cec321c1fe31a7c698edf68` |
| `pod-archive-onnxruntime-extensions-c-0.12.0.zip` | `542be5904cf2cc93db6b8afcd11b023b001333e3151bea8bff1c7b1cf8959fab` |

## Using it without editing your manifest

Keep `https://github.com/microsoft/onnxruntime-swift-package-manager` in your `Package.swift` and add a
SwiftPM mirror, e.g. `<workspace>.xcworkspace/xcshareddata/swiftpm/configuration/mirrors.json`:

```json
{
  "object" : [
    {
      "mirror" : "https://github.com/wangxp95277-cmd/onnxruntime-swift-package-manager",
      "original" : "https://github.com/microsoft/onnxruntime-swift-package-manager"
    }
  ],
  "version" : 1
}
```

Other versions are not provided.
