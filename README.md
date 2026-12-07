# Models for Phonometrica

Model files that [Phonometrica](https://github.com/jeychenne/phonometrica) downloads on demand. They are
published as assets of this repository's releases, not committed to it.

## Forced alignment: `wav2vec2-xlsr-53-espeak-cv-ft-f16.gguf` (release `alignment-v1`)

Multilingual phone recognizer by Meta AI (Facebook AI Research):
[facebook/wav2vec2-xlsr-53-espeak-cv-ft](https://huggingface.co/facebook/wav2vec2-xlsr-53-espeak-cv-ft),
wav2vec2 XLSR-53 fine-tuned on Common Voice with phone transcriptions from espeak.

- License: Apache License 2.0 (see [LICENSE](LICENSE)).
- Changes: this is a modified version of the original model. Its PyTorch weights were converted to the GGUF format,
  stored as 16-bit floating-point numbers, with `tools/convert_wav2vec2.py` from Phonometrica's source code:

  ```
  python tools/convert_wav2vec2.py facebook/wav2vec2-xlsr-53-espeak-cv-ft \
      wav2vec2-xlsr-53-espeak-cv-ft-f16.gguf --type f16 --license apache-2.0
  ```

- Size: 657,556,736 bytes
- SHA-256: `b2e88b3fe4106108f2dd9d3fdeb147087e68115c7d71f0d553b77f3ddcdcd249`
