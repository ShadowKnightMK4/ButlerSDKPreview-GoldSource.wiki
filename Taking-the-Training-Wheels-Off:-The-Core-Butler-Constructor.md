# 📖 Taking the Training Wheels Off: The Core `Butler` Constructor

The facade `ButlerStarter` object will get you chatting quickly in your project, but maximum power and custom routing are available through direct `Butler` object initialization. 

Below is the primary constructor. Note that more than a few parameters happily accept `null` and will provide sensible defaults. *(Note: Using the Discoverer Tool is planned for another wiki page).*

```csharp
var Jeeves = new Butler(
    new EnvironmentApiKeyMgr(),      // 1. Key Vault,  can't be null
    OpenAiProvider,                  // 2. LLM Provider (setup earlier), can't be null
    new ButlerChatCompletionOptions(),// 3. Chat Options, can be null if provider allows
    "gpt-4o",                        // 4. Model Choice, can't be null
    "OPENAI.KEY",                    // 5. Vault Key ID,  shouldnt0
    new TrenchCoatChatCollection(),  // 6. Chat Memory Collection
    new ToolPostProcessing(),        // 7. Post-Processor / QoS
    new ToolResolver()               // 8. Tool Execution Resolver
);
```

Let's walk through them one by one.

---

### #1. The Key Vault (`IButlerVaultKeyCollection`)
> **Class Name Example:** `EnvironmentApiKeyMgr`  
> **Is Required:** YES  
> **Dev Supplied:** Yes, but ButlerSDK has several defaults to pick from.  
> **Role:** How to get API keys into the session object to authenticate models.

This first argument is how to inject sensitive data (typically API keys) into the chat session object. `ButlerSDK.Core` includes a few flavors, such as creating keys in memory (`InMemoryApiKey`), loading from encrypted files (`WindowsVault`), or loading from the environment (`EnvironmentApiKeyMgr`). 

**Q: Does this propagate to the tools I add?**  
**A:** No. As of `v1.2.5`, this specific argument is used strictly by the `Butler` chat object to  grab an API to send to the LLM provider. When you instantiate your own tools (e.g., `new ButlerTool_RestAPI_GetPublicIP(myVault)`), you pass the vault directly into the tool's constructor.

---

### #2. The LLM Provider (`IButlerLLMProvider`)
> **Class Name Example:** `ButlerOpenAiProvider`  
> **Is Required:** YES  
> **Dev Supplied:** Yes, but ButlerSDK has built-in providers to pick from.  
> **Role:** The translation engine allowing the chat session object to talk to various LLMs.

This second argument dictates *how* Butler's chat session object will talk to your model. It cannot be null. You can get a quick Provider overview [here](https://github.com/ShadowKnightMK4/ButlerSDKPreview-GoldSource/wiki/%23-%F0%9F%93%96-ButlerSDK-Guide:-Understanding-&-Initializing-Providers).

---

### #3. The Chat Options (`IButlerChatCompletionOptions`)
> **Class Name Example:** `ButlerChatCompletionOptions`  
> **Is Required:** OPTIONAL (Pass `null` for defaults - *IF* the provider supports a default)  
> **Dev Supplied:** Can be.  
> **Role:** Holds the model's configuration (Temperature, Top-P, Tokens, Tool Choice). Your chosen provider should translate these to the specifics needed before sending to the LLM.

This is how the chat session object holds the model's configuration. It is the Provider's responsibility to translate these generic options into the vendor's specific API settings. If you pass `null`, the `Butler` object will safely pull from `Provider.ChatCreationProvider.DefaultOptions` (and will complain if the provider failed to supply defaults).

---

### #4. The Model Choice (`string`)
> **Is Required:** YES  
> **Role:** Which specific model to request when starting the chat session.

This argument (seen above as `"gpt-4o"`) dictates which model to request from the provider. It should not be `null` or empty, and the `Butler` orchestrator will throw an exception if it is.

---

### #5. The Vault Key ID (`string`)
> **Is Required:** YES  
> **Role:** The string identifier used to request the API key from Argument #1. 

*(e.g., `"OPENAI.KEY"`)*

**No, this isn't you passing a hard-coded API key (*I hope*).** 

This string is sent to the `IButlerVaultKeyCollection` instance passed in Arg #1. The vault is expected to look up this ID and return a `SecureString` instance of the actual API key. 

*Example:* If using the `EnvironmentApiKeyMgr`, passing `"OPENAI.KEY"` tells it to look for an environmental variable named exactly that, fetch the contents, and use it to commicate with the OpenAI provider - assuming that's the one you're using.


 **Never hardcode API keys in your source control!**

---

### #6. The Chat Memory Engine (`IButlerChatCollection`)
> **Class Name Example:** `TrenchCoatChatCollection`  
> **Is Required:** OPTIONAL (Defaults to `TrenchCoatChatCollection`)  
> **Role:** How Butler stores, sorts, and trims the chat history and has cross over with tool functionality.

This is the chat session memory object. If you want to roll your own (e.g., storing history in Redis or SQL), you'll need to implement `IButlerChatCollection` at a bare minimum, although implementing `IButlerTrenchImplementation` ALSO is highly recommended for tool-prompt steering needs.

If you pass `null`, Butler will make its own instance of `TrenchCoatChatCollection`. 
*(For a masterclass example of sharing one chat collection across multiple different LLM instances, see `TheWorks` poetry relay example [here](https://github.com/ShadowKnightMK4/ButlerSDKPreview-GoldSource/blob/master/Examples/TheWorks/GladosTest/CommonGroundGlados.cs)).*

---

### #7. The Post-Processor & QoS Guard (`IButlerPostProcessorHandler`)
> **Class Name Example:** `ToolPostProcessing`  
> **Is Required:** OPTIONAL  
> **Role:** Inspects streaming packets, logs telemetry, and acts as a circuit breaker for hallucinated answers.

Each packet of data the provider streams back to Butler is passed here to inspect, evaluate, and catalog. Once the AI says its turn is "done," if final Quality of Service (QoS) is enabled, this handler is responsible for looking at the output and determining if the answer is acceptable, or if it needs to force a silent **"Remedial Turn"** to make the AI fix its mistake before the user sees it. *(Full documentation on Remedial is on the list of things to do, but for now remedial is essential code on seeing an error in LLM output, reprompting and trying again before the user gets the finale output).*

---

### #8. The Tool Execution Engine (`IButlerToolResolver`)
> **Class Name Example:** `ToolResolver`  
> **Is Required:** OPTIONAL (Butler builds a default if `null`)  
> **Role:** Schedules, executes, and parses tool invocations.

When the Butler chat object receives a request to run a tool, this class manages the queue. It handles the input (translating between `OneShot` and `StreamAccumulation` provider modes), executes the C# tool request, and places the tool results back into the chat log. It also handles triggering post-tool-call prompt injections (which the Gemini provider strictly requires to maintain thought signatures).  The thought signtuare bug is referenced [here](https://github.com/ShadowKnightMK4/ButlerSDKPreview-GoldSource/issues/1)  but the fixed for it ended up being a new feature for providers to see and possible modify how a tool call did before sending back to butler ('IButlerLLMProvider_SpecificToolExecutionPostCall' - note if running your own Tool resolver, you'll need to ensure you detect this `IButlerLLMProvider_SpecificToolExecutionPostCall` interface in a provider and make a call to the routines after the finalizng a tool call).
