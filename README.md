# ExamPrep-ET models

Model files that the ExamPrep-ET app downloads when a student adds the AI
explainer. They run on the phone itself: questions and answers are not sent
anywhere.

| File | Version | Size | MD5 |
|---|---|---|---|
| [explainitnet-2.0.gguf](https://github.com/Zeaman/examprep-models/releases/tag/explainitnet-2.0) | 2.0 | 956 MB | `ed6ce66da2bcf363fcacbcb32a002571` |

ExplainItNet says a given explanation again in simple words. It is made for
that one task, works with the instructions in the app, and can make mistakes.
It is not a general chat model.

The app needs a 64-bit Android phone with 4 GB of memory.

## Licence

ExplainItNet 2.0 is made from [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B),
Copyright 2024 Alibaba Cloud, under the Apache License 2.0. The model files here
are under the same licence, see [LICENSE](LICENSE).

Changes made by YomTech Solutions: the word list was cut from 151,936 to 63,747
pieces, the model was trained further on short explanations of exam questions,
and its weights were made smaller for phones (GGUF, 4 bits).
