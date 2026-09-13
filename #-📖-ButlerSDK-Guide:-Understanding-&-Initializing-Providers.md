# ButlerSDK Guide: Understanding & Initializing Providers

[Home](Home) | [Architecture Overview](Architecture-Overview) | [Tool Sandboxing](Tool-Sandboxing) | [TrenchCoat Context](TrenchCoat-Context)

---

## 1.0 What is a ButlerSDK Provider?

At a high level, a **ButlerSDK Provider** is an abstraction layer that translates between ButlerSDK’s internal protocol and the underlying LLM's SDK (e.g., OpenAI, Google Gemini, Ollama) and back. The central chat session orchestrator (`Butler`) uses a Provider instance to communicate with whatever model or cloud endpoint you point it toward and query for chat client objects.

## 1.1 Initializing a ButlerSDK Provider (The 2-Step Pattern)

ButlerSDK currently includes three core providers:

- `ButlerOpenAiProvider` (OpenAI cloud)
- `ButlerGeminiProvider` (Google AI Studio & (IN PROGRESS) Vertex AI)
- `OllamaOpenAiProvider` (Local models via Ollama)

> **WARNING:** Creating a provider via `new Provider()` sets up configuration, but **you must call `.Initialize()` before passing the provider to `new Butler(...)`.** Passing an uninitialized provider will throw an `InvalidOperationException`. The chat object `Butler` expects `Initialize()` to be called first, and the core providers require initialization called before chat sessions can begin.

### Example A: Local Ollama (No API Key Required)

```csharp
// 1. Create the provider instance (defaults to http://localhost:11434/v1/)
var prov = new OllamaOpenAiProvider(null);

// 2. Initialize the provider before passing it to Butler
prov.Initialize();
```

### Example B: OpenAI / Cloud Provider (Key Required)

```csharp
using SecureStringHelper;

// 1. Create the provider instance
var prov = new ButlerOpenAiProvider();

// 2. Wrap your environment key into a SecureString and initialize
using (var secureKey = new SecureString())
{
    string rawKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY") 
        ?? throw new InvalidOperationException("OPENAI_API_KEY environment variable is missing.");

    secureKey.AssignStringThenReadOnly(rawKey);

    // Initialize the provider
    prov.Initialize(secureKey);
}
```

### Example C: Passing the Initialized Provider to Butler

```csharp
Butler jarvis = new Butler(
    Keys: keys, 
    Provider: prov, // The initialized provider
    Opts: prov.DefaultOptions, 
    ModelChoice: targetModel, 
    LLMKEYVAR: keyName
);
```

---

## 2.0 How Providers and ButlerSDK Communicate - _(needed if you want to write your own)_

### 2.1 The Core Client Factory (`IButlerChatCreationProvider`)

All providers implement `IButlerChatCreationProvider`. The `Butler` orchestrator queries this interface to:

- Spawn underlying `IButlerChatClient` instances for the requested model.
- Retrieve provider-specific `DefaultOptions` (temperature, penalties, top-p).
- Enumerate supported models dynamically via `.SupportedModels` (useful for discovery tools, though Butler's core chat handler does not strictly require model enumeration to execute turns).

### 2.2 Tool Translation (`CreateChatTool`)

```csharp
public object CreateChatTool(IButlerToolBaseInterface butlerToolBase);
```

This method translates a generic ButlerSDK tool definition into the provider’s native tool format (e.g., `ChatTool` for OpenAI, `FunctionDeclaration` for Gemini).

### 2.3 Advanced Post-Call Tool Markup (OPTIONAL)

Supported via `IButlerLLMProvider_SpecificToolExecutionPostCall` for persisting **Google Gemini Thought Signatures** (`GeminiModelThinking`). 

If your provider implements this, right before tool calls are finalized in the chat handler (`Butler`), your code is called to enable moving provider-specific metadata from the tool call request into the tool call reply message.

### 2.4 Tool Streaming Modes (OPTIONAL)

- **StreamAccumulation:** Tool fragments are assembled across streaming chunks before execution.
- **OneShot:** Tool requests arrive in a single packet and execute immediately.

Default is `StreamAccumulation`. If your provider requires `OneShot` execution (e.g., Gemini), your provider should implement the `IButlerLLMProviderToolRequests` interface and return `ToolProviderCallBehavior.OneShot`.

---

## 3.0 Resilient Error Recovery (`IButlerLLMProvider_RecoverOptions`) (OPTIONAL)

Allows providers to participate in Butler's mid-stream retry loop, catching network hiccups and deciding whether to sleep and retry. This interface is optional; if not implemented, any exception thrown while Butler is streaming replies from provider will bubble up directly to the host application.

---

## 4.0 Preprocessors (PPR / `IButlerChatPreprocessor`) (OPTIONAL)

Sits between the chat history and the provider to sanitize, transform, or rewrite conversation history before provider translation occurs.
