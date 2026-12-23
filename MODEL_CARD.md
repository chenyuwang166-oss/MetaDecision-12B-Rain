---
license: apache-2.0
license_link: https://ai.google.dev/gemma/docs/gemma_4_license
base_model: google/gemma-4-12B-it-qat-q4_0-unquantized
pipeline_tag: text-generation
---

# MetaDecision-12B-Rain

Decision service for JevBench. Model repository: `MeTask-Rain/MetaDecision-12B-Rain`. The service records its weight revision in `MODEL_MANIFEST.json`.

Service repository: `https://github.com/chenyuwang166-oss/MetaDecision-12B-Rain`.

Training base: Google's `google/gemma-4-12B-it-qat-q4_0-unquantized`, revision `b6ed86275a6a5735884e208bfed95b445a684ca2`.
Served base: the quantized base in `MeTask-Rain/MetaDecision-12B-Rain`, at the weight revision recorded in `service/MODEL_MANIFEST.json`. The AWQ serving profile uses the checkpoint's compressed-tensors format, which vLLM detects from its configuration.
Adapter weights: `MetaDecision-12B-Rain adapter`.

Weights: Apache-2.0, subject to the applicable [Gemma 4 licence](https://ai.google.dev/gemma/docs/gemma_4_license) and [use policy](https://ai.google.dev/gemma/prohibited_use_policy). Service code: MIT. Retain the upstream licence and attribution notices when redistributing.

See [README.md](README.md) for operation and [DISCLOSURE.md](DISCLOSURE.md) for release disclosure.

<details><summary>Service code licence notice</summary>

```text
MIT License

Copyright (c) 2026 MeTask (Hangzhou MeTask Technology Co., Ltd.)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
