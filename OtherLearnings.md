# Dec 3, 2026

# Slice-Based Evaluation — When Average Accuracy Hides Failures

## **1. Concept**

An enterprise LLM achieves 94% accuracy during evaluation. Is it ready for production?

Not necessarily. It may perform exceptionally well on common requests but poorly on less frequent, business-critical ones.

**Slice-based evaluation** divides an evaluation dataset into meaningful subsets and measures performance independently for each subset.

Unlike aggregate evaluation, it reveals *where* a model fails.

## **2. Realistic Business Case**

An AI-powered HR assistant answers employee questions about company policies.

**Evaluation results**

Accuracy

General HR policies

**98%**

800 evaluation samples

Leave management

**92%**

150 evaluation samples

Payroll and compensation

**60%**

50 evaluation samples

Overall accuracy

# **95.2%**

Worst-performing slice

# **60%**

Illustrative evaluation of 1,000 responses.

Despite excellent overall accuracy, the assistant incorrectly answers 40% of payroll-related questions.

An aggregate release threshold of 90% would approve this deployment. A slice-specific threshold would block it.

## **3. Production-Oriented Python**

Using Fairlearn's `MetricFrame`, which supports calculating aggregate and subgroup-level metrics.

**Expected output:**

```
Overall accuracy: 0.95
general: 0.98
leave: 0.92
payroll: 0.60
BLOCKED
```

The non-zero exit code allows a CI/CD pipeline to block deployment automatically. Only approved category labels and evaluation scores are processed, avoiding exposure of raw employee data.

## **4. When to Use and Avoid**

**Use:** Enterprise copilots, multilingual applications, document extraction, regulated workflows and model release pipelines.

**Avoid:** Drawing conclusions from slices with insufficient samples or arbitrarily creating hundreds of segments without business justification.

The example's 50-sample minimum is illustrative, not a guarantee of statistical reliability.

## **5. Architectural Decision Takeaway**

Define evaluation slices around business-critical dimensions such as document type, language, workflow complexity and transaction risk.

**Architecture principle:** Do not approve a GenAI deployment solely on aggregate accuracy. Establish minimum quality thresholds for every business-critical segment.

Topic ledger updated: Slice-Based Evaluation / Segment-Specific Quality Gates (E).


# Nov 30, 2026

## Distributed Consistency
- CAP theorem: During a network partition, affected distributed operations cannot guarantee both strong consistency and full availability.
- Business invariants: Identify constraints that must never be violated before selecting a consistency model.
- Majority quorum: For N voting replicas, a majority requires ⌊N/2⌋ + 1 replicas.
- Session consistency: Provides read-your-own-writes guarantees without requiring global strong consistency.
- Bounded staleness: Limits how far reads may lag behind writes.
- Split-brain: Competing leaders independently modifying authoritative state can compromise correctness.
- Fencing tokens: Monotonically increasing ownership tokens allow storage systems to reject stale workers.
- Escrow pattern: Preallocate bounded resource rights to enable independent regional transactions while preserving global constraints.
- Reconciliation is not prevention: Correcting a violation afterward is unacceptable when the business invariant must never be breached.
  
Takeaway: The best architecture does not necessarily provide the strongest consistency everywhere. It provides the minimum consistency guarantees necessary to preserve each business invariant.


# Nov 2, 2026

# Cross-Modal Retrieval — Searching Images Using Natural Language

**Domain:** C — Multimodal AI  
**Reading time:** 2–3 minutes

## 1. Concept

Imagine searching an image catalog using this description:

> "A black coffee machine with a stainless steel milk frother."

Traditional image search requires filenames, tags, or manually written descriptions.

**Cross-modal retrieval** allows you to search images directly using text, even when the images have no descriptions.

Models such as **CLIP (Contrastive Language–Image Pretraining)** encode text and images into a shared vector space.

```text
TEXT QUERY                     IMAGE CATALOG
"Black coffee machine"        Product images
       │                            │
       ▼                            ▼
  Text Encoder                Image Encoder
       │                            │
       ▼                            ▼
  Text Vector                 Image Vectors
       │                            │
       └──────────┬─────────────────┘
                  ▼
          Cosine Similarity
                  ▼
          Most Relevant Images
```

The key innovation is that **two different data types can be compared mathematically** because their representations occupy the same embedding space.

Unlike conventional text embeddings, CLIP learns relationships between visual content and language. [Sbert](https://sbert.net/examples/sentence_transformer/applications/image-search/README.html?utm_source=chatgpt.com)

## 2. Realistic Business Case

An e-commerce company maintains 50,000 product photographs.

Many products have incomplete descriptions.

A customer searches:

**"Brown leather office chair with wooden armrests."**

Instead of relying exclusively on product metadata, the application compares the query's text embedding against precomputed image embeddings.

It returns the closest visual matches.

This can improve product discovery without requiring someone to manually describe every photograph.

## 3. Production-Oriented Python Code

Using `sentence-transformers`, which supports CLIP-based image and text embeddings.

Install:

```bash
pip install sentence-transformers pillow pydantic-settings
```

Create a `catalog/` directory containing product images.

```python
import logging
from pathlib import Path

from PIL import Image
from pydantic import Field
from pydantic_settings import BaseSettings
from sentence_transformers import SentenceTransformer

logger = logging.getLogger(__name__)
Image.MAX_IMAGE_PIXELS = 20_000_000


class Settings(BaseSettings):
    image_dir: Path = Path("catalog")
    max_images: int = Field(default=40, ge=1, le=100)


def search_images(query: str) -> tuple[str, float]:
    if not query.strip() or len(query) > 200:
        raise ValueError("Invalid search query")

    cfg = Settings()

    try:
        paths = sorted(
            p for p in cfg.image_dir.iterdir()
            if p.is_file()
            and p.suffix.lower() in {".jpg", ".jpeg", ".png"}
            and p.stat().st_size <= 8 * 1024**2
        )[:cfg.max_images]

        if not paths:
            raise ValueError("No eligible images found")

        images = []
        for path in paths:
            with Image.open(path) as img:
                images.append(img.convert("RGB"))

        model = SentenceTransformer(
            "sentence-transformers/clip-ViT-B-32",
            trust_remote_code=False,
        )

        image_vectors = model.encode(
            images, normalize_embeddings=True
        )
        query_vector = model.encode(
            query, normalize_embeddings=True
        )

        scores = image_vectors @ query_vector
        best = int(scores.argmax())

        logger.info("image_search_completed")
        return paths[best].name, float(scores[best])

    except Exception:
        logger.exception("image_search_failed")
        raise


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    print(search_images("brown leather office chair"))
```

**What matters:**

`model.encode(images)` converts photographs into vectors.

`model.encode(query)` converts the search text into a vector.

`image_vectors @ query_vector` calculates cosine similarities because the vectors are normalized.

The highest-scoring image is returned.

These similarity scores represent relative matching strength, **not calibrated probabilities**.

The image-encoding approach is supported by Sentence Transformers' official documentation. [Sbert](https://www.sbert.net/docs/input_formats.html?utm_source=chatgpt.com)

For deployment, use an approved, version-pinned model and initialize it once per worker rather than reloading it for every request.

## 4. When to Use and Avoid

**Use:** Product image search, visual asset discovery, searching photographs without captions, and finding images using natural-language descriptions.

**Avoid:** Tasks requiring precise OCR, exact numerical information from images, or reliable interpretation of complex technical diagrams. General-purpose CLIP models are not designed to guarantee these capabilities.

## 5. Architectural Decision Takeaway

For small catalogs, images can be compared directly in memory, as demonstrated above.

For large catalogs:

```text
Images → CLIP → Precomputed Vectors → Vector Database
                                           ↑
User Query → CLIP Text Encoder ────────────┘
                                           ↓
                                      Top-K Images
```

Precompute image embeddings during ingestion rather than regenerating them for every search.

**Architecture principle:** When users need to find visual content using language, consider a shared image-text embedding model instead of converting every image into a textual description first.

---

**Topic ledger update:** Cross-Modal Text-to-Image Retrieval / CLIP (C)


# Oct 21, 2026

## 🧠 Why an AI Can Feel Faster Without Being Faster

**Domain:** H — Inference & Serving  
**Reading time:** 2–3 minutes

### 1. Concept

Normally, an application waits for an LLM to generate its complete answer before displaying anything.

**Streaming** changes this: the model sends pieces of its response as they become available.

```text
WITHOUT STREAMING
User → LLM generates entire answer → Display
       |------- 8 seconds -------|

WITH STREAMING
User → LLM → First text → More text → Complete
             0.8 sec                  8 sec
```

*Times are illustrative.*

The total generation time might remain eight seconds, but the user starts receiving information much earlier.

This introduces an important performance metric:

**TTFT (Time to First Token):** How long until the first generated output becomes available?

Streaming primarily improves *perceived responsiveness*, not necessarily total processing time.

OpenAI's Responses API supports streaming through **Server-Sent Events (SSE)**, transmitting incremental output as typed events. [OpenAI Developers](https://developers.openai.com/api/docs/guides/streaming-responses?utm_source=chatgpt.com)

### 2. Realistic business case

Imagine an enterprise AI assistant explaining a complex financial report.

Without streaming, users stare at a loading indicator for 15 seconds.

With streaming, they see:

```text
0.9s  "Revenue increased..."
2.1s  "The primary driver was..."
4.5s  "However, operating costs..."
15s   Complete explanation
```

The backend might consume approximately the same resources, but the user can start reading immediately.

### 3. Production-oriented code

Using **FastAPI + OpenAI's asynchronous SDK**:

```python
import json
import logging
from collections.abc import AsyncIterator

from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from openai import AsyncOpenAI, OpenAIError
from pydantic import BaseModel, Field
from pydantic_settings import BaseSettings

logger = logging.getLogger(__name__)


class Settings(BaseSettings):
    model: str = Field(min_length=1)


cfg = Settings()
client = AsyncOpenAI(timeout=30, max_retries=1)
app = FastAPI()


class ChatRequest(BaseModel):
    question: str = Field(min_length=1, max_length=3000)


def sse(event: str, text: str) -> str:
    return f"event: {event}\ndata: {json.dumps(text)}\n\n"


@app.post("/chat")
async def chat(data: ChatRequest):

    async def generate() -> AsyncIterator[str]:
        completed = False

        try:
            stream = await client.responses.create(
                model=cfg.model,
                input=data.question,
                stream=True,
                max_output_tokens=600,
                store=False,
            )

            async with stream:
                async for event in stream:
                    if event.type == "response.output_text.delta":
                        yield sse("text", event.delta)

                    elif event.type == "response.completed":
                        completed = True
                        yield sse("done", "")

                    elif event.type in (
                        "error", "response.failed",
                        "response.incomplete"
                    ):
                        logger.warning("generation_failed")
                        yield sse("error", "Generation unsuccessful")
                        return

            if not completed:
                yield sse("error", "Response incomplete")

        except OpenAIError:
            logger.exception("streaming_failed")
            yield sse("error", "Service unavailable")

    return StreamingResponse(
        generate(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache"},
    )
```

Configure `MODEL` and `OPENAI_API_KEY` through environment variables. Deploy the endpoint behind authentication and appropriate rate limits.

**Important lines:**

`stream=True` instructs the model API to stream output.

`response.output_text.delta` represents newly generated text.

`yield` forwards each piece immediately to the client.

FastAPI's `StreamingResponse` supports this asynchronous streaming pattern. [FastAPI](https://fastapi.tiangolo.com/advanced/custom-response/?utm_source=chatgpt.com)

### 4. When to use it

**Use:** Conversational assistants, AI copilots, document explanations, interactive research tools, and applications generating lengthy answers.

**Don't use:** Workflows that must validate the entire output before displaying it, such as regulated recommendations or responses requiring complete security checks.

Streaming introduces an important tradeoff: **partial output becomes visible before the full response has been validated**. OpenAI also highlights this moderation challenge in its streaming guidance. [OpenAI Developers](https://developers.openai.com/api/docs/guides/streaming-responses?utm_source=chatgpt.com)

### 5. Architecture takeaway

Measure three distinct things:

| Metric | What it tells you |
|---|---|
| TTFT | How quickly the user sees the first output |
| Total latency | How long the complete response takes |
| Output throughput | How quickly subsequent tokens arrive |

A model with lower total latency isn't necessarily the one that feels most responsive.

**Architecture principle:** For interactive GenAI applications, optimize both actual latency and perceived latency. Streaming is often an effective way to improve user experience without changing the underlying model.

# When Your LLM Evaluation Score Lies

**Domain:** E — Evaluation & Quality Engineering  
**Reading time:** 2–3 minutes

### 1. Concept

Imagine an LLM scoring 95% on an evaluation benchmark.

Impressive—but what if the model has already encountered some of those questions during training?

This is **data contamination**, also called training-test leakage.

The model might be recalling familiar answers rather than demonstrating its ability to solve new problems.

```text
Training Data ────────┐
                      │
               Overlapping examples
                      │
Evaluation Data ──────┘
                      ↓
                Inflated scores
```

**Key distinction:** A high evaluation score does not necessarily indicate strong generalization to unseen problems.

### 2. Realistic business case

An enterprise fine-tunes an LLM to classify customer support tickets.

It uses 10,000 historical tickets for training and 2,000 for evaluation.

Initial accuracy: **94%**.

However, many evaluation tickets are nearly identical to training examples.

After removing overlapping examples, suppose accuracy drops to **81%**.

The original evaluation was misleading because the test dataset wasn't sufficiently independent.

The numbers are illustrative, but the underlying problem is well established.

### 3. Production-oriented code

We can detect potential overlap using **MinHash + Locality-Sensitive Hashing (LSH)**.

MinHash creates compact signatures representing text similarity. LSH efficiently identifies likely near-duplicates without comparing every document against every other document.

Python's `datasketch` library implements both. [Ekzhu](https://ekzhu.com/datasketch/documentation.html?utm_source=chatgpt.com)

```python
import logging

from datasketch import MinHash, MinHashLSH
from pydantic import Field
from pydantic_settings import BaseSettings

logger = logging.getLogger(__name__)


class Settings(BaseSettings):
    overlap_threshold: float = Field(
        default=0.85, gt=0.0, le=1.0
    )


cfg = Settings()


def fingerprint(text: str) -> MinHash:
    words = text.casefold().split()

    if not words:
        raise ValueError("Empty evaluation text")

    signature = MinHash(num_perm=128)

    for i in range(max(1, len(words) - 2)):
        phrase = " ".join(words[i:i + 3])
        signature.update(phrase.encode("utf-8"))

    return signature


def validate_eval_split(
    training: dict[str, str],
    evaluation: dict[str, str],
) -> None:

    if not training or not evaluation:
        raise ValueError("Both datasets are required")

    index = MinHashLSH(
        threshold=cfg.overlap_threshold,
        num_perm=128,
    )

    for record_id, text in training.items():
        index.insert(record_id, fingerprint(text))

    flagged = sum(
        bool(index.query(fingerprint(text)))
        for text in evaluation.values()
    )

    logger.info(
        "contamination_check",
        extra={"flagged_examples": flagged},
    )

    if flagged:
        raise ValueError(
            f"{flagged} evaluation examples may overlap training"
        )
```

**What the code does:**

1. Generates similarity fingerprints for training examples.
2. Builds an efficient similarity index.
3. Checks evaluation examples for likely overlap.
4. Blocks the evaluation pipeline when suspicious examples are found.

This is a screening mechanism, not proof of contamination. LSH is approximate, and semantically equivalent paraphrases may escape detection. Flagged examples should be reviewed.

### 4. When to use it

**Use:** Fine-tuning pipelines, benchmark construction, model comparisons, and release evaluations.

**Don't rely on it alone:** When evaluating proprietary foundation models whose original training datasets are inaccessible. You cannot comprehensively detect contamination without knowing what those models encountered.

### 5. Important development

A **May 19, 2026 research paper**, *LLM Benchmark Datasets Should Be Contamination-Resistant*, argues that conventional benchmark construction is insufficient and proposes designing evaluations that resist training-data memorization. [arXiv](https://arxiv.org/abs/2605.19999?utm_source=chatgpt.com)

The broader architectural lesson is that contamination prevention should be part of benchmark design, not merely a cleanup exercise.

### 6. Architecture takeaway

For enterprise GenAI evaluations, distinguish:

| Question | What it measures |
|---|---|
| Can the model answer familiar questions? | Potential memorization |
| Can it answer genuinely unseen questions? | Generalization |

**Architecture principle:** Keep evaluation datasets independent, versioned, and protected from training pipelines.

> **An evaluation dataset is not a reliable test simply because you call it a test dataset.**

# Oct 13, 2026

## Metamorphic Testing 
— Test LLMs Without Knowing Every Correct Answer

**Domain:** E — Evaluation & Quality Engineering  
**Reading time:** 2–3 minutes

### 1. Concept

Traditional software testing works like this:

```text
Input → Expected Output → Compare
```

But LLMs can produce many different valid answers. Defining the exact expected output for every question is difficult.

**Metamorphic Testing** solves this differently.

Instead of checking whether an answer matches a reference, it checks whether the model behaves **consistently when the input changes in a way that should not affect the result**.

For example:

**Question A:** "I was charged twice for my order."

**Question B:** "My order has two identical charges."

Both should be classified as `BILLING`.

If the model classifies A as `BILLING` but B as `OTHER`, we have discovered a reliability problem.

The key idea:

> **Test relationships between outputs, rather than requiring a known correct answer for every input.**

### 2. Realistic business case

Imagine an AI-powered customer-support system that classifies tickets into:

`BILLING | DELIVERY | OTHER`

Your test dataset contains 500 tickets.

The model achieves 96% classification accuracy.

Sounds good!

But when you paraphrase those same tickets, 12% receive different classifications.

This exposes something your original accuracy test missed: **the model is sensitive to irrelevant wording differences**.

### 4. When to use it

**Use:** LLM classification, extraction, reasoning, multilingual applications and agent decision-making where semantically equivalent inputs should produce consistent outcomes.

**Don't use:** When changing the input legitimately changes the expected outcome. For example, adding "not" can reverse a sentence's meaning.

Also, paraphrases must be verified to preserve the original meaning.

### 5. Important 2026 development

A March 24, 2026 paper, **LLMORPH**, demonstrated automated metamorphic testing using 36 transformation relationships across four NLP benchmarks.

The researchers performed more than **561,000 test executions**, demonstrating how this approach can uncover inconsistencies without requiring human-labeled answers for every test. [arXiv](https://arxiv.org/abs/2603.23611?utm_source=chatgpt.com)

### 6. Architecture takeaway

Enterprise GenAI evaluations should answer two different questions:

| Evaluation | Question |
|---|---|
| Accuracy testing | Is the answer correct? |
| Metamorphic testing | Does the answer remain consistent under irrelevant input changes? |

**A model can achieve high accuracy on your benchmark while remaining unreliable when real users phrase questions differently.**

Metamorphic testing helps expose that weakness before deployment.

---

**Topic ledger update:** Metamorphic Testing / semantic invariance  
**Domain:** E — Evaluation & Quality Engineering

# Oct 9, 2026

## SQL Knowledge Nugget: Conditional Aggregation using `CASE WHEN`

&#x20;2-minute read

### Concept

Conditional aggregation lets you calculate totals for only those rows that meet a specific condition.

For example, suppose you want to calculate the total revenue from paid orders, ignoring pending and cancelled orders.

```
SELECT SUM(CASE WHEN status = 'paid' THEN amount END)
FROM orders;
```

### How it works

Consider this `orders` table:

| Order | Status    | Amount |
| ----- | --------- | ------ |
| 1     | paid      | 100    |
| 2     | pending   | 200    |
| 3     | paid      | 300    |
| 4     | cancelled | 150    |

The `CASE WHEN` expression checks each row:

- If `status = 'paid'`, return `amount`.
- Otherwise, return `NULL`.
- `SUM()` adds the values, ignoring `NULL`.

Result: 400 (100 + 300)

### Why not just use `WHERE`?

You can use `WHERE` when calculating one conditional total. But `CASE WHEN` is particularly useful when calculating multiple conditional totals in a single query.

```
SELECT
    SUM(CASE WHEN status = 'paid' THEN amount END) AS paid,
    SUM(CASE WHEN status = 'pending' THEN amount END) AS pending
FROM orders;
```

Result:

| paid | pending |
| ---- | ------- |
| 400  | 200     |

### Production tip

If no rows match a condition, `SUM()` returns `NULL`, not zero.

Use `COALESCE()` to handle this:

```
COALESCE(SUM(CASE WHEN status = 'paid' THEN amount END), 0)
```

Key takeaway: `CASE WHEN` decides which values to include, while `SUM()` performs the aggregation.

END closes CASE, just as a closing parenthesis ) closes an opening parenthesis (.

# Oct 8, 2026

Recursive chunking is a text-splitting strategy used in RAG (Retrieval-Augmented Generation) to divide large documents into smaller chunks while preserving meaningful text boundaries as much as possible.

### How it works

Instead of blindly splitting text every 500 characters, recursive chunking tries different separators in order of priority:

1. Paragraphs (`\n\n`) — Try splitting at paragraph boundaries.
2. Lines (`\n`) — If a chunk is still too large, split at line boundaries.
3. Sentences or spaces — Split further when necessary.
4. Characters — As a last resort, split the text to meet the size limit.

The process repeats until every chunk fits the configured size.

### Example

Suppose you have a document with three paragraphs and a maximum chunk size of 500 characters.

Original document

Paragraph 1 — 300 characters

Paragraph 2 — 800 characters

Paragraph 3 — 200 characters

Recursive splitting

Chunk 1

Paragraph 1

300 characters

Chunk 2

Paragraph 2A

\~400 characters

Chunk 3

Paragraph 2B

\~400 characters

Chunk 4

Paragraph 3

200 characters

Illustrative output. Actual chunks depend on separators, whitespace, overlap, and how the splitter combines smaller sections.

### Python example using LangChain

```
from langchain_text_splitters import RecursiveCharacterTextSplittersplitter = RecursiveCharacterTextSplitter(    chunk_size=500,    chunk_overlap=50,    separators=["\n\n", "\n", ". ", " ", ""])chunks = splitter.split_text(document)
```

Here:

- `chunk_size=500`: Target maximum of 500 characters.
- `chunk_overlap=50`: Repeats some text across adjacent chunks to help preserve context.
- `separators`: Defines the order in which boundaries are attempted.

### Why use it in RAG?

Advantages: Better preservation of paragraphs and sentences than fixed-size splitting, usually improving the coherence of retrieved chunks.

Limitation: It doesn't actually understand meaning. It follows structural boundaries, so it can still split an important explanation across chunks.

Key distinction: Recursive chunking is structure-aware, whereas semantic chunking uses embeddings or other semantic signals to identify changes in meaning.

For most text-based RAG applications, recursive chunking is a good starting strategy before considering more sophisticated approaches.

# Oct 7, 2026

## Lost in the Middle 
— Context Position Can Change the Answer

### Concept

A model may support a **100K-token context window**, but that does **not** mean it uses every position equally well.

“**Lost in the Middle**” describes a common pattern where relevant information is easier for an LLM to use when it appears near the **beginning or end** of a long prompt, and harder when buried in the middle.

```text
Beginning        Middle               End
   ★               ↓                  ★
 strong use     weaker use         strong use
```

The original TACL study found this effect even in models explicitly designed for long contexts. [MIT Press Direct](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00638/119630/Lost-in-the-Middle-How-Language-Models-Use-Long?utm_source=chatgpt.com)

A May 22, 2026 study tested newer long-context models and still found substantial position-dependent failures on reasoning tasks, although some newer models had improved considerably. [arXiv](https://arxiv.org/abs/2605.23170?utm_source=chatgpt.com)

The important lesson:

> **Context-window capacity tells you what fits, not what the model will reliably use.**

---

### Practical case study

Imagine your RAG system retrieves 15 policy sections for:

> “Can this customer receive a refund after 45 days?”

The critical exception appears in chunk #8.

```text
Prompt

Chunk 1
Chunk 2
...
Chunk 8  ← critical exception
...
Chunk 15
Question
```

Retrieval may be perfect—the correct evidence is present—but the model can still overlook it.

This explains an important production failure mode:

```text
Retrieval Recall@K = excellent

but

Answer accuracy = poor
```

The problem may therefore be **context utilization**, not retrieval.

---

### Production-oriented mitigation

Assume retrieval and reranking have already happened. This function only changes **where important chunks are placed**:

```python
import logging
from pydantic import BaseModel, Field

logger = logging.getLogger(__name__)


class Chunk(BaseModel):
    text: str = Field(min_length=1)
    score: float = Field(ge=0.0, le=1.0)


def edge_pack(chunks: list[Chunk], max_chars: int = 12_000) -> str:
    if max_chars <= 0:
        raise ValueError("max_chars must be positive")

    ranked = sorted(chunks, key=lambda c: c.score, reverse=True)

    selected: list[Chunk] = []
    used = 0

    for chunk in ranked:
        if used + len(chunk.text) > max_chars:
            continue

        selected.append(chunk)
        used += len(chunk.text)

    # Put highly ranked evidence near both prompt edges.
    start: list[str] = []
    end: list[str] = []

    for index, chunk in enumerate(selected):
        target = start if index % 2 == 0 else end
        target.append(chunk.text)

    logger.info("context_packed", extra={"chunks": len(selected)})

    return "\n\n".join(start + list(reversed(end)))
```

Notice what this is **not** doing:

```text
reranking → deciding WHAT is important

edge packing → deciding WHERE important evidence appears
```

Those are separate concerns.

---

### When to use it

Use position-aware context design when prompts contain **many retrieved documents, long conversation histories, contracts, reports, or large codebases**.

It is especially worth testing when the correct evidence is retrieved but answer quality mysteriously deteriorates as context grows.

### When not to use it

Don't assume every model always has a perfect U-shaped weakness. Position sensitivity varies by model, task, distractors, and context length.

And don't solve a 10K-token problem by inventing complicated context engineering if the model already handles it reliably.

---

### 2026 development

Recent research suggests this is still not a solved problem. A March 2026 theoretical study argued that the familiar start/end advantage may arise partly from structural properties of causal transformers themselves, rather than only from training or positional encodings. [arXiv](https://arxiv.org/abs/2603.10123?utm_source=chatgpt.com)

So simply advertising a larger context window does **not automatically eliminate positional bias**.

### Architecture takeaway

When evaluating long-context systems, test not only:

```text
Is the correct evidence present?
```

but also:

```text
Does accuracy change when the same evidence
moves from beginning → middle → end?
```

> **Retrieval quality tells you whether the model received the right information. Context-utilization testing tells you whether it actually used it.**

**Ledger update:** Lost in the Middle / positional context bias — **Prompting & Context Engineering**.


# Oct 6, 2026

## Shadow Deployment 
— Test a New Model on Real Traffic Without Serving Its Answers

### Concept

A new LLM may look better on benchmarks yet still break your application because of subtle differences in formatting, refusals, tool use, latency, or cost.

A **shadow deployment** lets you test the candidate model against **real production requests** while users continue receiving responses from the current model.

```text
Production request
      │
      ├──→ Current model ──→ User
      │
      └──→ Candidate model ──→ Evaluation only
```

The candidate's answer is **never returned to the user**.

Amazon SageMaker's shadow testing uses exactly this pattern: the production variant serves requests while a configurable percentage is replicated to a shadow variant whose responses are not returned. [AWS Documentation](https://docs.aws.amazon.com/hi_in/sagemaker/latest/dg/shadow-tests-create.html?utm_source=chatgpt.com)

---

### Practical case study

Suppose your support assistant currently uses **Model A**, and you want to move to **Model B** because it is cheaper and stronger on public benchmarks.

Offline tests look good.

But production traffic contains things your test set missed:

- unusually long conversations,
- malformed customer input,
- rare product names,
- multilingual questions,
- edge-case refusals.

Instead of switching immediately:

```text
10% of production requests
          ↓ copy
 Model A        Model B
   ↓              ↓
 user          stored only
                  ↓
          compare quality
          latency
          cost
          schema failures
```

After sufficient evidence, move to a **canary deployment**, where a small percentage of users actually receive Model B.

OpenAI's current evaluation guidance explicitly recommends evals when **upgrading or trying new models**, because generative systems can vary even when the application code does not. [OpenAI Developers](https://developers.openai.com/api/docs/guides/evals?utm_source=chatgpt.com)

---

### Compact production pattern

```python
import asyncio
import logging
import random

from openai import AsyncOpenAI
from pydantic import BaseModel
from pydantic_settings import BaseSettings

logger = logging.getLogger(__name__)
client = AsyncOpenAI()


class Settings(BaseSettings):
    production_model: str
    candidate_model: str
    shadow_rate: float = 0.10


class Result(BaseModel):
    text: str


cfg = Settings()


async def generate(model: str, prompt: str) -> Result:
    response = await client.responses.create(
        model=model,
        input=prompt,
    )
    return Result(text=response.output_text)


async def run_shadow(prompt: str) -> None:
    try:
        candidate = await generate(cfg.candidate_model, prompt)

        # Persist only approved evaluation metadata/output.
        logger.info(
            "shadow_completed",
            extra={"output_chars": len(candidate.text)},
        )

    except Exception:
        # Shadow failures must never break the user request.
        logger.exception("shadow_model_failed")


async def handle_request(prompt: str) -> Result:
    if not prompt.strip():
        raise ValueError("Prompt must not be empty")

    if random.random() < cfg.shadow_rate:
        asyncio.create_task(run_shadow(prompt))

    return await generate(cfg.production_model, prompt)
```

In a real system, use a durable queue rather than an in-process background task if losing shadow evaluations during restarts matters.

Also avoid blindly storing production prompts: apply your normal **PII, retention, and access-control policies**.

---

### When to use it

Use shadow deployment when changing:

- foundation models,
- model providers,
- major prompt versions,
- fine-tuned models,
- agent reasoning models.

It is particularly valuable when production traffic is more diverse than your test dataset.

### When not to use it

Don't shadow every request indefinitely.

It can nearly double inference cost during the test and may duplicate sensitive data processing.

For small applications with excellent representative offline evaluation, a limited canary may be sufficient.

---

### Architecture takeaway

Treat a model upgrade differently from a normal library upgrade.

A strong rollout path is:

```text
Offline eval
     ↓
Shadow traffic
     ↓
Canary traffic
     ↓
Gradual rollout
     ↓
100%
```

> **Public benchmarks tell you whether a model is generally better. Shadow traffic tells you whether it is better for your application.**

**Ledger update:** Shadow Deployment / production model upgrade validation — **Production Operations**.

# Sep 29, 2026

## Metamorphic Testing 
— Test LLM Reliability Without Knowing the “Perfect” Answer

### Concept

Traditional software testing assumes you know the expected output:

```text
input → expected output
```

LLMs make that harder because many valid answers may exist.

**Metamorphic testing** solves this by testing a **relationship between outputs** instead of checking one exact answer.

Example:

> Original: “Classify this support ticket: *I was charged twice*.”

Then create a harmless variation:

> “Please classify this support ticket: *I was charged twice*.”

If the model changes from **Billing** to **Technical Support**, something is wrong.

The rule being tested is:

> **Irrelevant wording changes should not change the underlying decision.**

This is especially useful when exact gold answers are expensive or impossible to define.

Recent research is making this approach much more practical. A 2026 system called **LLMORPH** automated metamorphic testing across 36 transformation rules and more than 561,000 test executions, specifically targeting inconsistencies without requiring human-labelled answers. :chatgpt-content-reference{index="0"}

---

### Practical case study

Imagine an AI system classifying customer complaints into:

```text
Billing
Technical
Cancellation
General
```

You want these two inputs to produce the same result:

```text
"My invoice contains a duplicate charge."

"Hi, could you please help? My invoice contains a duplicate charge."
```

You can generate test transformations such as:

- add polite wording,
- reorder non-essential sentences,
- add irrelevant background,
- paraphrase the request.

If classification changes too often, you have found a **robustness problem** even without knowing the exact wording the model “should” produce.

---

### Production-oriented example

Here the test verifies **invariance under irrelevant text changes**:

```python
import logging
import os
from enum import Enum

from openai import OpenAI
from pydantic import BaseModel

logger = logging.getLogger(__name__)


class Category(str, Enum):
    BILLING = "billing"
    TECHNICAL = "technical"
    CANCELLATION = "cancellation"
    GENERAL = "general"


class Classification(BaseModel):
    category: Category


client = OpenAI()
MODEL = os.getenv("LLM_MODEL", "gpt-5.6-luna")


def classify(text: str) -> Category:
    if not text.strip():
        raise ValueError("Input must not be empty")

    try:
        response = client.responses.parse(
            model=MODEL,
            input=(
                "Classify the support request. Ignore politeness, "
                "writing style, and irrelevant background.\n\n"
                f"{text}"
            ),
            text_format=Classification,
        )

        result = response.output_parsed
        if result is None:
            raise RuntimeError("No structured classification returned")

        return result.category

    except Exception:
        logger.exception("classification_failed")
        raise


def assert_invariant(original: str, transformed: str) -> None:
    first = classify(original)
    second = classify(transformed)

    if first != second:
        raise AssertionError(
            f"Metamorphic test failed: {first=} {second=}"
        )
```

The production idea is not the specific transformation—it is building a **library of transformations that should preserve or predictably change behavior**.

---

### When to use it

Use metamorphic testing when:

- outputs are subjective or non-deterministic,
- creating large labelled test sets is expensive,
- you care about robustness to paraphrasing, formatting, language, or irrelevant context,
- you're testing classifiers, RAG systems, agents, safety behavior, or reasoning.

### When not to use it

Don't use it instead of ordinary testing when you **do know the exact correct output**.

For example:

```text
2 + 2 = 4
```

should simply be tested directly.

Also, the transformation rule itself must be valid. If your supposedly “irrelevant” change alters meaning, the test becomes misleading.

---

### Important development

Metamorphic testing is becoming particularly interesting for **LLM reasoning and safety evaluation**. A 2026 survey covering 93 studies found it being applied to hallucination, fairness, robustness, RAG, dialogue, and agents, while newer work also uses logically equivalent transformations to expose reasoning defects that static benchmarks miss. :chatgpt-content-reference{index="1"}

### Architecture takeaway

A strong GenAI evaluation stack should not ask only:

> **“Was the answer correct?”**

It should also ask:

> **“Does the system behave consistently when the input changes in ways that should not matter?”**

That gives you a second dimension of quality:

**correctness + behavioral robustness**

## Direct Preference Optimization (DPO) 
— Teach the Model Which Answer Is Better

### Concept

Sometimes there isn't one objectively “correct” response.

Consider two answers to the same customer-support question:

```text
A: Correct, concise, cites the policy, admits uncertainty.
B: Correct, but verbose and makes an unsupported recommendation.
```

With **Supervised Fine-Tuning (SFT)**, you give the model the answer you want.

With **Direct Preference Optimization (DPO)**, you give it:

```text
Prompt
   ├── Chosen response   ✓
   └── Rejected response ✗
```

The model learns to make **preferred responses more likely than rejected ones**.

The important architectural difference from traditional RLHF is that DPO does **not require training a separate reward model and then running reinforcement learning**. It converts preference learning into a simpler optimization objective. :chatgpt-content-reference{index="0"}

---

### Realistic case study

Suppose an enterprise AI assistant generates technically correct architecture recommendations, but reviewers consistently prefer answers that:

- state assumptions explicitly,
- separate facts from recommendations,
- mention risks,
- avoid unnecessary verbosity.

You collect several thousand real prompts and have architects compare two candidate answers:

```text
"Which database should we use?"

Chosen:
"Given your multi-region write requirement, consider..."

Rejected:
"PostgreSQL is definitely the best database..."
```

DPO can teach the model this **judgment style** more effectively than trying to encode hundreds of subtle preferences into a system prompt.

---

### When to use it

Use DPO when humans can **reliably say “A is better than B”** but writing an exact gold answer is difficult—for tone, helpfulness, reasoning style, summarization quality, safety behavior, or domain-specific judgment.

### When **not** to use it

Don't reach for DPO when:

- the problem is missing knowledge → use retrieval.
- you have clear correct outputs → SFT may be simpler.
- reviewers cannot consistently agree on preferences.
- you only have a handful of examples.

Poor preference data simply teaches the model **poor preferences**.

---

### Architecture takeaway

Choose the post-training technique based on the **feedback signal you actually possess**:

```text
Correct target answers      → SFT

A is better than B          → DPO

Verifiable reward / outcome → RL-style methods
```

Current libraries such as TRL now support DPO alongside SFT, GRPO, reward modeling and newer post-training approaches, reflecting how **post-training has become its own architectural layer rather than a single “fine-tuning” technique**. :chatgpt-content-reference{index="3"}

> **Key principle:** When the requirement is subjective quality rather than factual correctness, learning from **comparisons** can be more natural than learning from perfect answers.

# Sep 28, 2026

---

**1. Every corpus holds two kinds of fact, and retrieval can only work on one.**

- *In the document* — what it says: the procedure, the clause, the torque value, the definition. This is similarity's job.
- *About the document* — its standing in the world: in force or superseded, applicable to which entity, who may see it, valid between which dates, live or withdrawn. Never reliably recoverable from the text.
- The test: **if an authority could change the fact without editing a single word of the document, it is a fact about it.** A revision is superseded by a decision, not by a rewrite.
- Facts about a document are metadata — structured, deterministic, applied before similarity runs.

**2. Presence is not addressability.** Being written in the document does not make a fact usable by retrieval. Two conditions must both hold:

- *The query's own words must point at it.* "Torque sequence for the aft flange" shares almost no vocabulary with "Effective for serials 1200–1450", so the applicability line is near-invisible to that query. Same mechanism as a clause separated from its qualifier.
- *The answer must be a passage to read, not a test to apply.* Embeddings rank by closeness. They do not evaluate booleans, ranges, dates or set membership — 1327 and 1237 are near-identical as tokens.
- Corollary: pasting the constraint into every chunk does not fix it. The disqualified document is still retrieved, the check becomes the model's judgement, and the repeated boilerplate dilutes every embedding.

**3. Passage to read → retrieval. Test to apply → structured field.** The sorting rule for any requirements list.

- Tests to apply: status, permission, membership, range, date comparison, version.
- Passages to read: procedures, definitions, clauses, explanations, values stated in context.

**4. Currency is relative, never global.** "Latest" is a property of a document; "in force" is a relationship.

- In force = **for this entity, for this task, on this date.** One document can be current for one customer, aircraft or jurisdiction and superseded for another.
- Retaining superseded versions is usually a requirement, not technical debt: audit and investigation ask what was approved on the date of the event.
- So "delete the old ones" is the wrong fix — it destroys the time dimension. Constrain per query instead.

**5. Filter or rank? One question decides it.** Does violating the constraint make the answer *wrong or unsafe*, or merely *less good*?

- Wrong or unsafe → **hard pre-filter, before similarity, fail closed.** Entitlements, currency, effectivity, withdrawal.
- Less good → **ranking signal.** Preferences, source seniority, recency bias, house style.
- Three enforcement points, in descending strength: pre-filter (never enters the pipeline) → post-filter (already read and logged — for entitlements that is the breach) → prompt instruction (probabilistic, never a control).
- A hard filter converts a fuzzy judgement into permanent, invisible deletion. Ranking demotes and leaves the material reachable.

**6. Every filter is a dependency you now own.** Determinism is not free safety.

- A missing or wrong value excludes the document with **no error**. Silent and absolute.
- Each field needs a source system, a freshness SLA, a missing-value alarm and an explicit empty-result path.
- "Add a structured field for everything" is not caution — it is more ways to lose documents invisibly.
- Engineering note: in graph-based vector indexes a very selective pre-filter can degrade recall. An implementation concern, not a reason to move a safety check downstream.

**7. Two procedures to run on any architecture question.**

*Locating the fault — the layer test:*

- State the failure as "it returned X instead of Y because Z".
- Find the stage that owns Z: ingestion → chunking → indexing → retrieval → reranking → context assembly → generation.
- Label each option with the stage it acts on. An option acting on a different stage cannot fix the fault — that is the discriminating reason, read off the labels rather than invented.

*Naming the residual risk — three questions:*

- What does this remove, and who needed it?
- What does this now depend on that did not exist before? Name the field, feed or team — not "latency" or "expense".
- How would anyone find out it went wrong? If the answer is "they would not", that is the risk.

**Canonical order:** entitlements → metadata → similarity → context expansion → rerank → generate. Deterministic before probabilistic, always.

# Sep 2, 2026

## Late Interaction Retrieval 
— ColBERT for Fine-Grained Matching

### Concept

Most embedding search compresses an entire chunk into **one vector**.

That is fast, but it can lose detail. A document about “SAP payroll integration failures” may contain many important concepts, yet all are squeezed into one representation.

**Late interaction models such as ColBERT keep multiple token-level vectors instead.** At query time, each query token is matched against the most relevant document token using **MaxSim**, preserving much finer semantic detail. ([Qdrant][1])

This is **not late chunking**. Late chunking improves how a chunk embedding is created; late interaction changes how query and document representations are compared.

### Practical case study

Suppose your support knowledge base contains a long troubleshooting article covering:

> SAP authentication, timeout handling, certificate expiry, RFC failures, and payroll errors.

A user asks:

> “Why does payroll fail only when the SAP certificate rotates?”

A single-vector embedding may broadly classify the article as “SAP troubleshooting.”

ColBERT can independently align **payroll**, **certificate**, and **rotation** with the relevant parts of the document, making it useful as a high-precision reranker.

A practical production pattern is:

**fast dense retrieval → top 50 candidates → ColBERT reranking → top 5 → LLM**

Qdrant currently supports this two-stage pattern directly: dense retrieval can prefetch candidates and a multivector ColBERT query can rerank them in the same query operation. ([Qdrant][2])

FastEmbed currently exposes `LateInteractionTextEmbedding`, using `.embed()` for documents and `.query_embed()` for queries. Qdrant recommends disabling HNSW indexing on the ColBERT multivectors when they are used purely for reranking, because the dense index already performs candidate retrieval. ([Qdrant][1])

### When to use it / when not to

Use late interaction when retrieval quality matters for **long or multi-topic documents, technical documentation, contracts, research, and queries containing several important concepts**.

Avoid running ColBERT across your entire large corpus if ordinary dense or hybrid retrieval already works well. Multivectors require more storage and MaxSim scoring is more computationally expensive. The usual production pattern is therefore **retrieve cheaply first, rerank precisely second**. ([Qdrant][1])

### Architecture takeaway

There is an important progression in retrieval design:

**single vector → hybrid retrieval → reranking → late-interaction reranking**

You do not necessarily replace your existing vector search with ColBERT.

You can use:

**Dense/BM25 = candidate generator**
**ColBERT = precision layer**
**LLM = answer generator**

**Key principle:** *Use expensive semantic precision only on the small set of documents that have already earned the right to be examined closely.*

[1]: https://qdrant.tech/course/essentials/day-5/colbert-multivectors/ "Multivectors for Late Interaction Models - Qdrant"
[2]: https://qdrant.tech/documentation/tutorials-search-engineering/using-multivector-representations/ "Multivectors and Late Interaction - Qdrant"




# Aug 25, 2026

## Plan a Responsible AI Strategy

**Study-guide position:** The current AB-620 guide still places **“Plan responsible AI strategy”** immediately after *Plan channels and deployment*. ([Microsoft Learn][1])

The mistake to avoid is thinking Responsible AI means:

> “Microsoft already has content filters, so we're covered.”

It doesn't.

A **Responsible AI strategy** is your design for keeping the *whole agent system*—model, data, tools, users, people affected by its decisions, and operating environment—within acceptable boundaries throughout its lifecycle. Microsoft explicitly treats Responsible AI as a design concern from the first architecture decisions, not a compliance check added immediately before production. ([Microsoft Learn][2])

---

## Start with Microsoft's six principles

Microsoft's Responsible AI framework uses six principles:

| Principle                | Ask yourself                                                          |
| ------------------------ | --------------------------------------------------------------------- |
| **Fairness**             | Does the agent treat comparable people comparably?                    |
| **Reliability & safety** | Does it behave predictably and fail safely?                           |
| **Privacy & security**   | Does it protect information and respect access boundaries?            |
| **Inclusiveness**        | Can the intended range of users successfully use it?                  |
| **Transparency**         | Do users understand that AI is involved and what its limitations are? |
| **Accountability**       | Is a person or team ultimately responsible for its behavior?          |

([Microsoft Learn][2])

A memory aid:

## **F-R-P-I-T-A**

**F**air
**R**eliable
**P**rivate
**I**nclusive
**T**ransparent
**A**ccountable

But the exam is unlikely to be interesting if it merely asks you to recite six words.

You need to translate the principles into **architecture decisions**.

---

# 1. Reliability and safety starts with scope

Suppose you build an HR agent.

Its intended purpose is:

> Answer employee-benefit questions from approved HR documentation.

Now a user asks:

> “Based on everything you know about me, should the company fire my manager?”

A poor design says:

> The model can generate an answer, therefore allow it.

A responsible design asks:

> **Is this within the intended use of the system?**

It isn't.

Your agent needs a defined **scope boundary**.

Conceptually:

```text
INTENDED
Benefits
Leave policies
Expense policies
HR processes

        │
        ▼

      AGENT

        │
        ▼

OUT OF SCOPE
Performance judgments
Employment decisions
Medical diagnosis
Legal advice
```

Generative AI's ability to answer something is **not evidence that the agent should answer it**.

This is one of the most important Responsible AI ideas.

---

# 2. Grounding is partly a Responsible AI control

Consider:

> “How many weeks of parental leave do employees receive?”

Without grounding, the LLM might answer from general knowledge.

That can create a perfectly fluent but completely incorrect corporate-policy answer.

Instead:

```text
Employee question
       ↓
Retrieve approved HR policy
       ↓
Generate answer from retrieved material
       ↓
Return grounded response
```

This improves **reliability** and **transparency**.

For tightly controlled scenarios, Copilot Studio allows makers to restrict generative answers rather than allowing answers from broader general knowledge. Microsoft's current guidance specifically notes that general knowledge can be disabled when agents should answer only within configured knowledge sources. ([Microsoft Learn][3])

### Exam reasoning

Requirement:

> “The agent must answer only from approved corporate policies.”

Think:

**constrain knowledge scope + grounding**

—not:

> “Give the model a very strong instruction to never hallucinate.”

Instructions help, but instructions aren't a substitute for architectural controls.

---

# 3. Human-in-the-loop is about consequence

Consider three actions.

### Action A

> Summarize an IT troubleshooting article.

Low consequence.

The agent can normally do that autonomously.

---

### Action B

> Categorize incoming support tickets.

Some consequence, but mistakes are usually reversible.

Autonomous execution plus monitoring might be acceptable.

---

### Action C

> Terminate an employee's access and payroll.

High consequence.

The design should probably not be:

```text
Agent decides
     ↓
Terminate employee
```

Instead:

```text
Agent detects/request action
       ↓
Prepare recommendation
       ↓
Human reviewer
       ↓
Approve / reject
       ↓
Execute
```

Microsoft's current Responsible AI guidance explicitly recommends human approval for consequential actions—especially those affecting **people, money, or compliance**, or those that are difficult to reverse. ([Microsoft Learn][2])

The rule isn't:

> “Every agent needs human approval.”

That would destroy much of the benefit of automation.

The better rule is:

> **Human oversight should scale with consequence and uncertainty.**

---

# 4. Responsible AI controls should scale with risk

Compare these agents:

### Agent 1 — Cafeteria agent

Answers:

> “What's for lunch today?”

Risk is low.

---

### Agent 2 — Procurement agent

Can approve:

> €500 purchases.

Risk is higher.

---

### Agent 3 — Credit-decision agent

Makes recommendations affecting whether customers receive loans.

Risk is much higher.

You should not apply identical governance effort to all three.

Think:

```text
LOW RISK
Informational
Reversible
Low sensitivity
       ↓
Lighter controls

MEDIUM RISK
Transactional
Some sensitive data
Financial effect
       ↓
Stronger evaluation + monitoring

HIGH RISK
People / money / legal / compliance
Hard to reverse
       ↓
Human oversight
Formal review
Extensive testing
Auditability
```

Microsoft recommends risk-tiering Responsible AI reviews so the amount of review and control scales with potential impact. ([Microsoft Learn][2])

---

# 5. Built-in safety ≠ complete Responsible AI strategy

Copilot Studio provides platform protections.

Microsoft currently applies content moderation to generative AI interactions, including protections aimed at:

* harmful or offensive content,
* jailbreaks,
* prompt injection,
* prompt exfiltration,
* copyright-related risks.

Content can be checked on both input and generated output. ([Microsoft Learn][4])

That's valuable.

But consider this agent:

> An AI recruiting assistant ranks candidates.

No user writes anything harmful.

No jailbreak occurs.

No security exploit occurs.

Yet the ranking systematically disadvantages a category of applicants.

Content filtering will not magically solve that problem.

That's a **fairness problem**.

Similarly:

> The agent confidently recommends the wrong insurance policy.

That may be a **reliability problem**.

> Users don't know an AI made the recommendation.

That's a **transparency problem**.

> Nobody owns the outcome.

That's an **accountability problem**.

So remember:

```text
PLATFORM GUARDRAILS
        ≠
COMPLETE RESPONSIBLE AI
```

Responsible AI is broader than content safety.

---

# 6. Transparency has two layers

Transparency does **not** necessarily mean:

> Show the user the model's internal reasoning.

Instead, users need appropriate information such as:

* this interaction involves AI,
* what the agent is intended to do,
* what it should not be trusted to do,
* whether an answer came from authoritative sources,
* when human escalation is appropriate.

Copilot Studio's generative-answer guidance recommends informing users that AI may be used in responses. ([Microsoft Learn][3])

For example:

### Weak

> “Your refund request was rejected.”

### Better

> “Based on the current refund policy and the order information available to me, this request doesn't appear eligible. You can request human review if you believe the information is incorrect.”

The second design preserves more **user agency**.

---

# 7. Responsible AI continues after deployment

Suppose your agent passed every test in January.

By June:

* documents have changed,
* users have discovered new prompting patterns,
* a model version has changed,
* business policy has changed,
* the agent has been given another tool.

Does the January approval prove the June agent is still responsible?

No.

Microsoft's current guidance explicitly treats Responsible AI as **continuous**: monitor groundedness, safety, escalations, and reported issues because models, data, usage, and regulations can change. ([Microsoft Learn][2])

Think lifecycle:

```text
DESIGN
  ↓
RISK ASSESSMENT
  ↓
TEST
  ↓
RELEASE
  ↓
MONITOR
  ↓
LEARN
  ↓
REASSESS
```

Responsible AI isn't a document.

It's a **feedback loop**.

---

# Enterprise example: Procurement Agent

Contoso wants an agent that:

1. explains procurement policy,
2. recommends suppliers,
3. raises purchase requests,
4. automatically approves low-value purchases.

A Responsible AI strategy might look like this:

### Explain policy

Use approved policy sources and grounded responses.

**Concern:** reliability.

---

### Recommend suppliers

Test recommendations for systematic bias and ensure recommendation criteria are defensible.

**Concern:** fairness + transparency.

---

### Raise a purchase request

Clearly show what data/action will be submitted.

**Concern:** transparency + accountability.

---

### Auto-approve €100 stationery purchases

Potentially acceptable with limits and audit logs.

**Concern:** reliability + accountability.

---

### Auto-approve a €750,000 supplier contract

Very different risk.

Add human review.

```text
Agent recommendation
      ↓
Procurement officer
      ↓
Approval
      ↓
ERP execution
```

Same technology.

Different **risk architecture**.

That distinction is exactly how you should approach scenario questions.

---

# Exam trap: Responsible AI vs security/governance

The **next AB-620 objective is security and governance**, so Microsoft deliberately treats these as related but separate planning concerns. ([Microsoft Learn][1])

A useful distinction:

### Responsible AI

> **Should the system behave this way, and what impact could its behavior have?**

Examples:

* bias,
* hallucination,
* unsafe autonomy,
* transparency,
* appropriate human oversight.

### Security/governance

> **What technical and administrative controls govern access and use?**

Examples:

* DLP/data policies,
* RBAC,
* environment governance,
* auditing,
* tenant policies.

There is overlap—especially around privacy—but don't collapse them into the same concept.

---

## Memory model: **S-G-H-M**

Before releasing an agent, ask:

**S — Scope**
What is it allowed to do?

**G — Ground**
What trusted information should support its answers?

**H — Human**
Which decisions/actions require human judgment?

**M — Monitor**
How will we detect failures after deployment?

If a scenario involves high-impact AI, mentally run **S-G-H-M**.

---

# Quick check

### 1. A benefits agent must answer only from approved HR policy documents. What's the strongest design direction?

**Answer:** Ground responses in approved sources and constrain the agent from relying on unrestricted general knowledge.

A prompt saying “please don't hallucinate” alone is not enough.

---

### 2. An autonomous agent wants to close a €2-million supplier contract after evaluating bids. What's the key Responsible AI concern?

**Answer:** The consequence of the action warrants **human oversight/approval**.

The question isn't simply whether the agent is technically capable of executing it.

---

### 3. Copilot Studio already provides content moderation. Does that eliminate the need to test an employee-selection agent for bias?

**Answer: No.**

Content safety and fairness are different Responsible AI concerns. Microsoft treats fairness, reliability/safety, privacy/security, inclusiveness, transparency, and accountability as separate principles. ([Microsoft Learn][2])

## One-sentence takeaway

> **For AB-620, a Responsible AI strategy means defining the agent's safe scope, grounding high-value answers, scaling human oversight to consequence, being transparent with users, and continuously evaluating the system—not merely relying on built-in content filters.**

[1]: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-620?utm_source=chatgpt.com "Study guide for Exam AB-620: Designing and Building Integrated AI Solutions in Copilot Studio | Microsoft Learn"
[2]: https://learn.microsoft.com/en-us/agents/center-of-excellence/responsible-ai?utm_source=chatgpt.com "Apply responsible AI | Microsoft Learn"
[3]: https://learn.microsoft.com/en-us/microsoft-copilot-studio/faqs-generative-answers?utm_source=chatgpt.com "FAQ for generative answers - Microsoft Copilot Studio | Microsoft Learn"
[4]: https://learn.microsoft.com/en-us/microsoft-copilot-studio/faqs-agent-creation?utm_source=chatgpt.com "FAQ for the agent creation from natural language experience - Microsoft Copilot Studio | Microsoft Learn"
