# ExamPrep-ET models

Model files that the ExamPrep-ET app downloads when a student adds one of the
AI helpers. Each is added by itself. They run on the phone: questions and
answers are not sent anywhere.

| File | Version | Size | MD5 |
|---|---|---|---|
| [explainitnet-2.0.gguf](https://github.com/Zeaman/examprep-models/releases/tag/explainitnet-2.0) | 2.0 | 956 MB | `ed6ce66da2bcf363fcacbcb32a002571` |
| [qevanet-1.0.gguf](https://github.com/Zeaman/examprep-models/releases/tag/qevanet-1.0) | 1.0 | 317 MB | `c4d8a89bdb1521663161bc84df15d02b` |

ExplainItNet says a given explanation again in simple words. QevaNet writes a
new question about something the student missed; its answers and the reason come
from a real, reviewed question. Each is made for that one task, works with the
instructions in the app, and can make mistakes. They are not general chat models.

The app needs a 64-bit Android phone with 4 GB of memory.

## Licence

ExplainItNet 2.0 is made from [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B),
Copyright 2024 Alibaba Cloud, under the Apache License 2.0. The model files here
are under the same licence, see [LICENSE](LICENSE).

QevaNet 1.0 is made from [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B),
Copyright 2024 Alibaba Cloud, under the same Apache License 2.0.

Changes made by YomTech Solutions: the word lists were cut from 151,936 to
63,747 pieces (ExplainItNet) and 61,046 pieces (QevaNet), the models were trained
further, on short explanations of exam questions and on exam questions, and
their weights were made smaller for phones (GGUF, 4 bits).
