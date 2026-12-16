# gatelane-models

Free model assets for [Gatelane](https://github.com/sahil311289/gatelane).

## Voice model

`ggml-base.en.bin` (141 MB, sha256 `a03779c86df3323075f5e796cb2ce5029f00ec8869eee3fdfb897afe36c6d002`)
is the Whisper `base.en` ggml model used by the bridge for local voice-note
transcription. It is stored as 30 parts (5 MB each, plus the last remainder)
under `model/`, with sizes and sha256 checksums listed in `model.json`.

Gatelane downloads `model.json` and the parts once into
`~/.config/gatelane/models/ggml-base.en.bin`, verifies every part and the joined
file by sha256, and then transcribes on this machine with `whisper.cpp`. No
external transcription API is called.

- Engine: https://github.com/ggml-org/whisper.cpp (MIT)
- Model source: https://huggingface.co/ggerganov/whisper.cpp (Whisper by OpenAI, MIT)
