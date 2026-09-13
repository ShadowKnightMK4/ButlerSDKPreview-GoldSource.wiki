If you arrived here by Googling a `SecurityException` thrown when calling `Butler.AddTool()`, don't panic! The SDK is functioning exactly as designed to protect your host machine. Tools will declare 'permissions' via C# attributes. The chat session object (butler) by default says no permissions are enabled. The SecurityException triggers when attempting to add a tool that has a requested permission the chat session object does *not* have enabled.

> **WARNING:** If a tool was created before the introduction of ToolSurfaceScope OR the developer forgot to declare permissions. The default system treats it the same as requesting *all* permissions, but the chat session object is the finale authority on what's allowed. If the chat session object has any permission at *not* enabled if requesting AllAccess, the tool will trigger a SecurityException on AddTool() and when running the tool.

### 1. What is `ToolSurfaceScope`?
At its heart, `ToolSurfaceScope` is a system where a tool *self-declares* what permissions it needs to run. Developers tag their C# tools using the `[ToolSurfaceCapabilities]` attribute located in the `ButlerProtocolBase.ToolSecurity` namespace.

> `[ToolSurfaceCapabilities]` is located in `Butler.Core.Abstractions` Project/NuGet.

For example, a tool might declare it needs `NetworkRead` or `DiskWrite`.  

> The chat session object (`Butler`) holds the master list of enabled permissions, and for safety reasons, it **defaults** to `NoPermissions` on when making a chat session object instance.

### 2. How to Fix the Exception
If you try to add a tool that requires `NetworkRead`, but your `Butler` instance hasn't been granted that permission, the SDK throws a `SecurityException`. 

To fix this, you must explicitly grant the required permissions to the chat session before adding the tool:

```csharp
using ButlerProtocolBase.ToolSecurity;

// 1. Create your chat session (See 'Taking the Training Wheels Off' wiki for args)
Butler Jeeves = new Butler(...); 

// 2. Grant the specific permissions required by your tools
// This green-lights any tool that has self-declared NetworkRead.
// Note if the Tool has self-declared NetworkRead and DiskRead for example, you'll need to add the ToolSurfaceScope.DiskRead value here too
Jeeves.ToolSurfaceScope = ToolSurfaceScope.NetworkRead;

// 3. Now you can safely add the tool
Jeeves.AddTool(new MyNetworkTool(keys));
```

### 3. The "2-Check Bouncer Pattern"
ButlerSDK by default enforces these permissions using a **2-Check Bouncer Pattern**:
1. **At the Door (`AddTool`)**: When you add a tool, the chat object performs an access check by comparing what the tool declares it needs vs what the chat object explicitly has allowed. If the tool claims to need flags that your chat session was not set to have enabled, it refuses the addition and throws a `SecurityException`.
2. **At the Invoke (Runtime)**: If you are using the default `ToolResolver`, it reevaluates the tool's permissions **again** when handling a request (typically by the LLM) to invoke the tool. If the chat session's permissions were lowered - for example, or a dynamic tool tried to bypass the front door, the resolver refuses to execute the tool.

### 4. The `AllAccess` Escape Hatch (Use With Caution!)
If you are doing quick local dev work with *tools you completely control and trust*, you can bypass the granular checks by granting all possible permissions:

```csharp
Jeeves.ToolSurfaceScope = ToolSurfaceScope.AllAccess;
```

> **# 🚨⚠️ BEWARE - Trading fail closed for ease of use !** 


> Setting `ToolSurfaceScope.AllAccess` effectively turns off the 2-Check Bouncer Pattern. It allows *any* valid ButlerSDK tool to be successfully added via `AddTool()` and the runtime resolve effecively when checking compares the tool's self-declared permssions with the authority (chat object) and sees all permissions are green lit.  Do not use this in production if you are executing untrusted LLM outputs with sensitive tools!

***