<div align="center">

<a href="https://qxotic.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qxoticai/assets/main/qxotic/banner.png?v=4">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/qxoticai/assets/main/qxotic/banner-light.png">
    <img alt="Quixotic AI" src="https://raw.githubusercontent.com/qxoticai/assets/main/qxotic/banner-light.png" width="100%">
  </picture>
</a>

<p><strong>AI sovereignty for the JVM</strong></p>

<p>
  <a href="https://central.sonatype.com/namespace/com.qxotic"><img src="https://img.shields.io/maven-central/v/com.qxotic/jinfer-bom?style=flat-square&label=Maven%20Central&color=d1563d&labelColor=211a15" alt="Maven Central"></a>
  <a href="https://pypi.org/project/jinfer/"><img src="https://img.shields.io/pypi/v/jinfer?style=flat-square&label=PyPI&color=d1563d&labelColor=211a15" alt="PyPI"></a>
  <a href="https://openjdk.org/projects/jdk/25/"><img src="https://img.shields.io/badge/Java-25%2B-d1563d?style=flat-square&labelColor=211a15" alt="Java 25+"></a>
  <a href="https://www.graalvm.org/latest/reference-manual/native-image/"><img src="https://img.shields.io/badge/GraalVM-Native_Image-d1563d?style=flat-square&labelColor=211a15" alt="GraalVM Native Image"></a>
  <a href="https://github.com/qxoticai/qxotic/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-d1563d?style=flat-square&labelColor=211a15" alt="Apache 2.0"></a>
</p>

<p>
  <a href="https://qxotic.ai">Website</a> ·
  <a href="https://qxotic.ai/jinfer">Docs</a> ·
  <a href="https://qxotic.ai/#benchmarks">Benchmarks</a> ·
  <a href="https://www.youtube.com/watch?v=S7x4DxwRnk4">Devoxx Talk</a> ·
  <a href="https://x.com/qxoticai">X</a> ·
  <a href="https://bsky.app/profile/qxotic.ai">Bluesky</a> ·
  <a href="https://www.linkedin.com/company/quixotic-ai">LinkedIn</a>
</p>

Java runs the critical software the world depends on. Now it runs AI too.<br>
Some called AI on the JVM **[quixotic](https://en.wiktionary.org/wiki/quixotic#English)**. We accepted the challenge and made it our mission.

</div>

---

## Java-first. Native speed.

[**jinfer**](https://github.com/qxoticai/qxotic/tree/main/jinfer) runs LLMs, vision, audio, speech and embedding models as a library inside the JVM process.
No model server, no network calls, no per-token bill.
Prompts and data stay in your application.

- **Native speed.** 2x faster prompt processing than `llama.cpp` on CPU (geometric mean over 182 configurations, up to 3.9x), decode on par ([benchmarks](https://qxotic.ai/#benchmarks)).
- **Fits your stack.** First-class providers for [Spring AI](https://github.com/qxoticai/qxotic/blob/main/jinfer/jinfer-spring-ai/README.md) and [LangChain4j](https://github.com/qxoticai/qxotic/blob/main/jinfer/jinfer-langchain4j/README.md), an OpenAI-compatible server, and [C and Python bindings](https://github.com/qxoticai/qxotic/blob/main/jinfer/jinfer-native/README.md).
- **Broad model support.** Gemma, Qwen, GPT-OSS, Llama, Granite, Nemotron, LFM, MiniCPM and more, loaded from GGUF.
- **One binary.** First-class [GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/) support.

Run it in Java:

```java
try (var model = JinferChatModel.builder()
        .model("LiquidAI/LFM2.5-350M-GGUF:Q8_0")
        .build()) {
    System.out.println(model.chat("Explain virtual threads in one sentence."));
}
```

Or try it in one line with [JBang](https://www.jbang.dev/):

```bash
jbang jinfer@qxoticai chat -m LiquidAI/LFM2.5-350M-GGUF:Q8_0
```

---

## The stack

| Module | Role | Summary |
|--------|------|---------|
| [**jinfer**](https://github.com/qxoticai/qxotic/tree/main/jinfer) | Inference engine | Chat, vision, audio, embeddings, reranking, decisions and text-to-speech |
| [**Tok'n'Roll**](https://github.com/qxoticai/qxotic/tree/main/toknroll) | LLM tokenization | Token-perfect tokenizers, pure Java, zero dependencies |
| [**jam**](https://github.com/qxoticai/qxotic/tree/main/jam) | Quantized matmul | Native kernels for x86, ARM and Apple Silicon, plus Vector API fallback |
| [**jota**](https://github.com/qxoticai/qxotic/tree/main/jota) | Tensor engine | Common tensor API for Java, C, CUDA, HIP, Metal, OpenCL and Mojo |
| [**gguf**](https://github.com/qxoticai/qxotic/tree/main/gguf) | GGUF reader/writer | `llama.cpp` model format, pure Java, zero dependencies |
| [**safetensors**](https://github.com/qxoticai/qxotic/tree/main/safetensors) | Safetensors reader/writer | Hugging Face model format, pure Java, zero dependencies |
| [**json**](https://github.com/qxoticai/qxotic/tree/main/json) | JSON parser/printer | Strict RFC 8259, ~25 KB, zero dependencies, zero reflection |

Each module is usable on its own. All are open source under Apache 2.0.

---

<div align="center">

**Running JVMs in production and want to integrate AI?**<br>
We help with integration, maintenance, performance engineering and private, sovereign AI.<br>
[hello@qxotic.ai](mailto:hello@qxotic.ai)

*Built in Zurich 🇨🇭. Accelerating (on) the JVM.*

</div>
