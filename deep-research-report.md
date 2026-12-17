```markdown
# OpenAI

OpenAI’s documentation emphasizes **clear, structured prompts** and model-specific settings. Key recommendations include:

- **Roles & Structure:** Use system messages to define the assistant’s role and tone (e.g. “You are a helpful assistant”). Use developer/user messages for instructions (e.g. “Talk like a pirate” in a developer message). Supply the task as a user prompt, and include examples or constraints explicitly (e.g. “Answer in JSON with fields X, Y.”).
- **Explicit vs. High-Level:** OpenAI distinguishes “GPT models” (e.g. general GPT-6) from “reasoning models” (with chain-of-thought). For reasoning models, give a high-level goal and let the model fill in steps; for GPT models, give detailed step-by-step instructions. For example, to solve a math problem, you might say “Compute 47×19” (explicit) or “I need step-by-step reasoning to solve 47×19” (reasoning mode).
- **Chain-of-Thought & Few-Shot:** Leverage techniques like Chain-of-Thought (Wei et al. 2022) and “Let’s think step by step” (Kojima et al. 2022) for complex reasoning. Provide few-shot exemplars when appropriate, formatting them clearly (e.g. “Example 1: … → Answer: …”).
- **Parameter Controls:** Adjust system parameters for control. OpenAI’s GPT-6 API has an `effort` parameter (low/medium/high) that controls depth of reasoning, and a `verbosity` setting to manage length. Use `medium` effort as a default and increase if the model seems too brief. Use `temperature` to control randomness. If the interface shows a “realtime” or speed toggle, set as needed (low latency often means less “thinking”).
- **Function/Tool Use:** OpenAI supports *function calling*. Define your functions in the API request (with JSON schemas) and instruct the model when to call them (e.g. “If you need to calculate, call the `solveMath` function”). The model will output a function call in JSON. Always include clear function descriptions. This is analogous to Anthropic’s tool calls.
- **Multimodal Prompts:** For vision-capable models (e.g. GPT-6 Terra), you can attach images or describe visual context. Begin with a system message specifying how to handle images (“You see the following image: [...]”), then ask the question. The docs do not give a detailed image-prompt guide, but treat it like asking about an attachment (e.g. “What are the items in this picture?”).
- **Context Window:** New GPT models have very large context (hundreds of thousands to 1M+ tokens). However, models tend to “lose” info in the middle. Put critical instructions at the start or end of context. For long documents, place the question at the end and consider splitting the prompt into sections.
- **Prompt Format:** Keep prompts concise and uncluttered. Use bullet lists or short paragraphs. If you include examples, separate them clearly (e.g. with headings or markers). State any output format explicitly (e.g. “Return a YAML list of steps.”).
- **Limitations & Safety:** GPT may hallucinate. To mitigate, instruct it to be factual, cite sources, or verify results (e.g. “Check your answer with a calculator”). Avoid ambiguous wording. OpenAI’s docs advise against “tricking” the model; if an answer is not possible, instruct it to say “unable to answer” rather than guess.
- **Model Selection:** OpenAI has multiple GPT-6.x models (Astra, Sol, etc.). Each is fine-tuned slightly differently (e.g. Terra is strong on multimodal reasoning). When preparing prompts, first choose the model (via system or API param) then apply its specific guide. There is no single “prompt style” that fits all models.

**Sources:** OpenAI’s Prompting guide and system cards (e.g. GPT-6.1 Terra) provide guidance. Research on prompting (Chain-of-Thought, etc.) informs best practices.

```

```markdown
# Anthropic (Claude)

Anthropic provides **model-specific prompt guides** for each Claude model. Current Claude models include:
- **Fable 5.2 / Mythos 5.2** – highest-reasoning, agentic (long-horizon) models.
- **Opus 5.5** – best for long-running coding and knowledge work.
- **Sonnet 5.5** – balanced speed/intelligence.
- **Haiku 5.5** – high-throughput, low-latency tasks (e.g. classification).

**Prompting patterns (from Anthropic docs):**
- **Effort (Thinking) Control:** All Claude 5.x models use an `effort` setting to control reasoning depth. Anthropic’s guides advise calibrating effort: start at default and test higher/lower if the model seems to underthink or overthink.  
- **Claude Fable 5.2:** Because Fable runs complex agentic tasks, prompts often need safeguards. The guide suggests: calibrate effort if the model is slow, instruct it to finish the entire task if it stops early (“Finish the whole task”), specify code ownership in instructions (to avoid rewriting code without credit), manage subagent creation, and provide progress updates during long tasks. These instructions are usually added to the system prompt. Also check “Refusals” if it declines.
- **Claude Opus 5.5:** The new Opus is faster. Anthropic recommends similar prompts to Opus 5.0. Key points: calibrate effort (Opus 5.5’s default is lower than 5.0’s); include a progress or “thinking” indicator in chat (the API has thinking always on by default). For agentic code tasks, instruct the agent to continue even if unattended (“Unattended agentic runs”) and to give progress updates. Mark any pasted user text so the model doesn’t confuse it with instructions. Use built-in tools for visual inputs as needed.
- **Claude Sonnet 5.5:** Sonnet is fastest but slightly less deep. The guide notes: recalibrate effort from Sonnet 5; explicitly direct how much initiative it should take (“Steer initiative and scope” if it does too much or too little). If using JSON outputs on reasoning tasks, ensure it has enough tokens (Sonnet may skip steps otherwise). Provide progress updates or allow it to ask before finishing long tasks. Emphasize tool usage for updated info (“Tool use in chat and knowledge work”).
- **Claude Haiku 5.5:** Haiku is lightweight. Anthropic notes: it uses `effort` instead of the old `budget_tokens`. Set effort to manage thinking (e.g. `low` for very high-volume tasks, `medium` default). When using search tools, always include the current date in the prompt to ground results. If a prompt includes “thinking off” plus JSON output, consider allowing it to use your own tools or re-enable thinking. For code tasks, tell it explicitly to verify changes (Haiku won’t test code by default). Ensure it acknowledges mid-task user messages and stays on its system instructions.
- **Tools & Structured Output:** Anthropic supports “tool calls” where the model outputs structured function calls (e.g. web search, code execution). Define tools in the API, and the model will call them as needed. You can also enforce JSON schema output via `output_config.format` (structured outputs), which guarantees valid JSON.
- **Multimodal:** Claude 5.x models can process images (see “Images and vision” docs). Prompt them by describing the image or asking questions about it. If using multimodal, include context tags as needed (Anthropic’s docs on vision can guide formatting).
- **Context Window:** Haiku and above support up to 100K+ context. Place critical instructions at edges of the context to avoid “lost in middle” issues. Use Anthropic’s “Context Editing” or “Compaction” features for very long histories.
- **General tips:** Use concise system prompts. Provide examples within `<example>` tags (Anthropic suggests using 3–5 examples in XML-like markup for complex tasks). End user prompts with clear questions. Avoid ambiguous wording. The “Prompting best practices” guide (shared across models) contains cross-cutting tips.

**Sources:** Anthropic’s official documentation for each model; their tool and structured-output guides. Prompt engineering research (CoT, ReAct, etc.) applies but should be validated per model.

```

```markdown
# Google (Gemini)

Google’s Gemini models come in several families. Official specs (context size, modalities) are documented, but detailed “how to prompt” guides are not published. Key points:

- **Gemini 4 Models:** *Carbon, Neon, Hydrogen* – all share a 1M-token context and support text, image, audio, video, and document inputs. Carbon is billed as the top reasoning model; Neon and Hydrogen are faster/cheaper variants. For prompting, treat them like other LLMs: use a system/user structure in chat, be explicit, and provide any needed few-shot examples. Chain-of-thought cues (e.g. “Let’s think step by step”) generally still work to improve reasoning, even if not documented by Google. 
- **Gemini Decision 2:** A specialized yes/no/multiple-choice model (256K context). It returns only decisions (max output 0 tokens). To use it, present a question with clear options (e.g. “A, B, C”) and expect a letter/“Yes-No” answer. Do not ask it to generate free-form text. It’s meant for fast, calibrated decisions.
- **Gemini Nano Banana 3:** An image-generation model. Use text prompts to generate or edit images. Include descriptive scene details. The output format is an image. (The docs highlight features like transparency and layers.) This is analogous to prompting DALL·E or Stable Diffusion: be specific about style, content, composition.
- **General Prompting:** With no vendor-specific guide, follow standard best practices. Use clear instructions, specify desired output format, and break tasks into steps if complex. Google’s API supports JSON formatting for structured output (by providing a JSON schema in the request). Use temperature and max_tokens to control creativity and length. 
- **Multimodal Inputs:** For models that accept images or video (Gemini 4, Omni), include the image/frame in the prompt and ask about it (e.g. “Describe the objects in the image” or “Given this photo, write a caption.”). For Omni video generation (e.g. Gemini Omni 1.2 Flash), prompts are longer descriptions of scenes; Google’s blog notes it can take text or reference images.
- **Context and Limitations:** The large context (1M) means you can include entire documents. However, large LLMs may neglect middle content, so repeat or emphasize key details. Check answers for hallucinations – Gemini is strong but not infallible. If unsure, use grounding phrases or provide facts.
- **Comparison:** In practice, prompting Gemini is similar to prompting GPT. Use polite, clear language. There are no known hidden “hacks.” For logic/math, try chain-of-thought cues; for factual queries, ensure up-to-date facts by priming (the API has a search tool integration). All techniques like ReAct, Tree-of-Thought apply but must be implemented manually if needed.
  
**Sources:** Google’s AI Studio lists the models and context lengths. (No official prompt guide; best practices derive from LLM research and usage.) 

```

```markdown
# Microsoft (Copilot)

Microsoft’s Copilot products (e.g. 365 Copilot, Security Copilot) use OpenAI’s GPT-4/GPT-4o models under the hood. There is **no public prompt-engineering guide** specific to Copilot. Key points:

- **User Prompts:** In Copilot, you write natural language requests (e.g. “Write an email thanking the team”). Prompts are treated like user messages to GPT-4. Use clear, complete sentences. Specify format if needed (“bullet points”, “formal tone”), but there is no separate “system” role you control.
- **No Model Tuning Knobs:** Unlike an API, Copilot doesn’t expose parameters like temperature or effort to the user. You cannot change model behavior except through wording. The guidelines for GPT-4 (from OpenAI) implicitly apply: be explicit, break tasks into steps, etc.
- **Integrated Tools:** Copilot has built-in access to Microsoft services (Bing search, Teams/Outlook data, etc.). When you ask Copilot to fetch information or schedule, it uses these automatically. As a prompt engineer, simply mention the task – Copilot will call its tools. (For example, “Find the latest sales figures” will trigger internal data retrieval.)
- **Multimodal:** Windows Copilot can do vision tasks. You can paste or upload an image and ask about it (“What are the top objects?”). The prompt is just text plus an attachment. For code, Security Copilot can ingest code snippets – prompt accordingly (“Explain what this code does”).
- **Context:** Copilot uses your personal or organizational context (e.g. your emails, files) automatically. You don’t manually feed context beyond your prompt. So ensure your prompt refers unambiguously to the relevant data (e.g. “Draft a reply to the email below: [email content here]”).
- **Limitations:** Copilot enforces the usual guardrails (no disallowed content). If Copilot misunderstands, rephrase or simplify the prompt. There’s no published advice on prompting that supersedes generic GPT-4 guidance. If Copilot refuses or fails, try adding clarifications (e.g. “Focus on the customer’s question and provide a helpful answer.”).
- **No Official Differences:** Microsoft does not publish distinct Copilot model names or guidelines. All advice is based on general large-model prompting. Where documentation is absent, fallback on broad LLM best practices (like those from OpenAI’s section).

**Source:** Microsoft’s official docs define only the concept of a prompt (user input) in Copilot. No other prompt-specific documentation is available.

```

```markdown
# Cross-Company Comparison

| Aspect                 | OpenAI GPT Models                  | Anthropic Claude Models            | Google Gemini Models         | Microsoft Copilot        |
|------------------------|------------------------------------|------------------------------------|------------------------------|--------------------------|
|**Prompt Roles**        | System, developer, user roles in chat API. Use system message for global instructions. | System and user roles (and “developer” role) similarly.   | Chat supports system/user roles (modeled on API), but no published specifics. | User’s text only (no user-accessible system message). |
|**Reasoning Control**   | `effort` parameter (low/med/high) to adjust chain-of-thought. Can use “Let’s think step-by-step” etc. | Always on `effort`; calibrate effort per model guide. No separate “chain-of-thought” toggle; rely on instructions. | No explicit “effort” setting documented. Use CoT phrases or few-shot reasoning like GPT. | Uses GPT-4 internally. Follow GPT-4 guidelines; no user control over effort. |
|**Output Control**      | `max_tokens`, `temperature`, `verbosity`, function calls, JSON output.  | Claude has deterministic output; supports `max_tokens`. Use structured outputs JSON via `output_config`. | Temperature & max_tokens available via GenAI API. Supports structured JSON responses by schema. | User specifies in natural language. Underlying GPT-4 obeys usual controls. |
|**Tools/Function Calls**| Yes – define and call functions (API features). The model generates structured function calls when needed. | Yes – Anthropic’s built-in tools (web search, calculator, etc.) invoked via API. Supports strict schema for tool calls. | Supports tool use via API (e.g. Google search, code execution). Must format prompts or use function-call API. | Copilot integrates Microsoft services (Search, Office, Graph) under the hood. Use natural instructions, no custom API for users. |
|**Multimodal Input**    | GPT-6 (Terra) can accept images/video. Prompt by including the image and asking about it. | Claude 5.x can accept images (see their “Images and vision” docs). Prompt by describing or querying the image content. | Gemini 4 accepts text, images, audio, video. Prompts include the media (e.g. “Analyze this image”). Gemini Omni can generate/edit video from text. Nano Banana generates images from text. | Windows/365 Copilot can use images (Vision) when attached. Text prompts refer to images. Copilot Chat is text-only (like ChatGPT). |
|**Context Window**      | Very large (hundreds of thousands to ~1M tokens). Keep important info at start/end. | Large (100k+ for Haiku; Fable/Opus likely similar). Use Anthropic’s context tools if needed. | Gemini 4: 1M tokens. Decision: 256K. Ensure prompts are well-structured (long context possible). | GPT-4 context (~100k). Copilot Chat uses long context but may truncate. Structure prompt clearly. |
|**Prompt Examples**     | Supports few-shot via chat messages or in prompt. | Supports examples (recommend `<example>` tags) in prompt for complex tasks. | Supports examples in prompt like other LLMs, though not documented. | Only chat history; users can manually paste example formats if desired. |
|**Published Guides**    | OpenAI’s prompt guide covers GPT vs reasoning models. No model-specific “battle plan” docs. | Anthropic publishes detailed guides per model (as summarized above). | No official prompt engineering docs; only model specs. | No official prompt docs. Rely on general GPT guidance (e.g. OpenAI’s GPT-4 tips). |

*Table: Comparison of prompt-engineering features and guidance across companies/models.*

```

**Bibliography / References:** Official documentation and papers referenced above: OpenAI prompt guide; Anthropic model pages and prompt engineering guides; Google Gemini model specs; Microsoft Copilot docs; and research papers (Wei et al. 2022; Kojima et al. 2022; Wang et al. 2022; Yao et al. 2022/2023; Liu et al. 2023; Schulhoff et al. 2024) as cited above.