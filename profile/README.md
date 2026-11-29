<div align="center">

<a href="https://qxotic.ai"><img src="https://raw.githubusercontent.com/qxoticai/assets/main/qxotic/banner.png?v=3" width="100%" alt="Quixotic AI: AI in a jar, AI sovereignty for the JVM"></a>

Java runs the critical software the world depends on. Now it runs AI too.<br>
Some called AI on the JVM, **[quixotic](https://en.wiktionary.org/wiki/quixotic#English)**. We accepted the challenge and made it our mission.

<a href="https://qxotic.ai"><img src="https://img.shields.io/badge/qxotic.ai-website-d1563d?labelColor=211a15" alt="Website"></a>
<a href="https://central.sonatype.com/namespace/com.qxotic"><img src="https://img.shields.io/maven-central/v/com.qxotic/jinfer-bom?label=Maven%20Central&color=d1563d&labelColor=211a15" alt="Maven Central"></a>
<a href="https://pypi.org/project/jinfer/"><img src="https://img.shields.io/pypi/v/jinfer?label=PyPI&color=d1563d&labelColor=211a15" alt="PyPI"></a>
<a href="https://github.com/qxoticai/qxotic/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-d1563d?labelColor=211a15" alt="Apache 2.0"></a>
<br>
<a href="https://www.linkedin.com/company/quixotic-ai"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8+PC9zdmc+Cg==" alt="Quixotic AI on LinkedIn"></a>
<a href="https://x.com/qxoticai"><img src="https://img.shields.io/badge/@qxoticai-000000?logo=x&logoColor=white" alt="Quixotic AI on X"></a>
<a href="https://bsky.app/profile/qxotic.ai"><img src="https://img.shields.io/badge/@qxotic.ai-0085FF?logo=bluesky&logoColor=white" alt="Quixotic AI on Bluesky"></a>
<a href="https://www.youtube.com/watch?v=S7x4DxwRnk4"><img src="https://img.shields.io/badge/Devoxx%20talk-FF0000?logo=youtube&logoColor=white" alt="Devoxx Belgium talk"></a>

</div>

---

### Pure Java. Native speed.

**jinfer** runs LLMs, vision, speech and embedding models as a library, inside the JVM process. No model server, no network calls, no per-token bill. Prompts and data stay in your application.

- **Native speed:** 2× faster prompt processing than llama.cpp on CPU (geometric mean over 182 configurations, up to 3.9×), decode on par. [Benchmarks](https://qxotic.ai/#benchmarks).
- **Fits your stack:** seamless integrations with **Spring AI** and **LangChain4j**.
- **Broad model support:** Gemma, Qwen, GPT-OSS, Llama, Granite, Nemotron, LFM and more, loaded from GGUF.
- **One binary:** first-class [GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/) support.

Try it in one line with [JBang](https://www.jbang.dev):

```sh
# Chat with a local model, no setup needed
jbang jinfer@qxoticai chat --model LiquidAI/LFM2.5-350M-GGUF:Q8_0
```

---

### The stack

| Project | What it does |
|---------|--------------|
| [**jinfer**](https://github.com/qxoticai/qxotic/tree/main/jinfer) | Inference engine: chat, vision, embeddings, speech-to-text, text-to-speech |
| [**Tok'n'Roll**](https://github.com/qxoticai/qxotic/tree/main/toknroll) | Token-perfect tokenizers for popular LLMs. Zero dependencies |
| [**jota**](https://github.com/qxoticai/qxotic/tree/main/jota) | Tensor engine. Write once, accelerate everywhere: Java, C, CUDA, HIP, Metal, OpenCL, Mojo |
| [**jam**](https://github.com/qxoticai/qxotic/tree/main/jam) | Quantized matrix multiplication: hand-tuned native kernels, pure-Java fallback on the Vector API |
| [**gguf**](https://github.com/qxoticai/qxotic/tree/main/gguf) | Read and write llama.cpp's GGUF format |
| [**safetensors**](https://github.com/qxoticai/qxotic/tree/main/safetensors) | Read and write Hugging Face's Safetensors format |

Each project is usable on its own. All are open source under Apache 2.0.

---

<div align="center">

**Running JVMs in production and want to integrate AI?**<br>
We help with integration, maintenance, performance engineering and private, sovereign AI.<br>
[hello@qxotic.ai](mailto:hello@qxotic.ai)

*Built in Zurich 🇨🇭. Accelerating (on) the JVM.*

</div>
