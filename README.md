# LaMa Core ML mirror

An unchanged copy of the LaMa image inpainting model in Core ML format, kept so that downloads do not depend on a single host.

The files are attached to the release [`v1`](../../releases/tag/v1).

| File | Size | SHA-256 |
|---|---:|---|
| `Manifest.json` | 617 B | `c814fff3cedf827c044094545ef80b0280b6cb8dd0e5c0bcf69fd31921191e58` |
| `model.mlmodel` | 1.1 MB | `06a100ef99e0fd16326a3a8c4a687d13f7b26f544ea906a75338932d8554f953` |
| `weight.bin` | 215.5 MB | `d0541f6044a94cd4982bfdac074fc1ccfe11d8f1f590c299d6b5071b501fc184` |

To rebuild `LaMa.mlpackage`, place them like this:

```
LaMa.mlpackage/Manifest.json
LaMa.mlpackage/Data/com.apple.CoreML/model.mlmodel
LaMa.mlpackage/Data/com.apple.CoreML/weights/weight.bin
```

Use compute units `all`, the configuration the conversion was checked with. Input is 800×800.

## Where the files come from

- Model: [advimman/lama](https://github.com/advimman/lama) — "Resolution-robust Large Mask Inpainting with Fourier Convolutions" (Suvorov et al., 2021, arXiv:2109.07161).
- Core ML conversion: [mlboydaisuke/LaMa-CoreML](https://huggingface.co/mlboydaisuke/LaMa-CoreML) on Hugging Face, revision `5ed76e3799ab4cad31381750d29880c267477e18`.

The files here are byte-for-byte the same as that revision; nothing was modified. Check the SHA-256 values above after downloading.

## License

Apache License 2.0, the same as the model and its conversion. See [LICENSE](LICENSE) and [NOTICE](NOTICE). This mirror is not affiliated with the authors.
