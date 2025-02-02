# **CompatLib Documentation**

## **Overview**

CompatLib is designed to streamline mod compatibility by providing a structured approach to detect and manage interactions between various mods. It offers utilities to check for the presence of specific mods and to register compatibility handlers that ensure seamless integration.

## **Getting Started**

### **Installation**

To integrate CompatLib into your modding project, follow these steps:

1. **Download CompatLib**: Ensure you have the latest version of CompatLib.

2. **Add to Project**: Include the CompatLib DLL in your project references.

3. **Namespace Inclusion**: At the beginning of your code files, include the CompatLib namespace:

   ```csharp
   using CompatLib;
   ```

### **Initialization**

Initialize CompatLib within your mod's main class by extending `ModSystem`:

```csharp
using Vintagestory.API.Common;

namespace YourModNamespace
{
    public class YourModSystem : ModSystem
    {
        public override void Start(ICoreAPI api)
        {
            base.Start(api);
            // Initialize CompatLib
            api.Logger.Notification("YourMod initialized with CompatLib support.");
        }
    }
}
```

## **Checking for Mod Dependencies**

Before implementing compatibility features, it's crucial to verify if the target mod is loaded. CompatLib provides the `ModChecker` utility for this purpose.

### **Example: Verifying Mod Presence**

```csharp
using Vintagestory.API.Common;

namespace YourModNamespace
{
    public class YourModSystem : ModSystem
    {
        public override void Start(ICoreAPI api)
        {
            base.Start(api);

            string targetModId = "targetmodid";

            if (ModChecker.IsModLoaded(api, targetModId))
            {
                api.Logger.Notification($"Mod '{targetModId}' is loaded.");
                // Proceed with compatibility handling
            }
            else
            {
                api.Logger.Warning($"Mod '{targetModId}' is not loaded. Compatibility features will be disabled.");
            }
        }
    }
}
```

In this example, replace `"targetmodid"` with the Mod ID of the mod you want to check. The `IsModLoaded` method returns a boolean indicating the presence of the specified mod.

## **Registering Compatibility Handlers**

CompatLib allows you to register handlers that manage interactions with other mods. These handlers ensure that your mod functions correctly alongside others.

### **Example: Registering a Compatibility Handler**

```csharp
using Vintagestory.API.Common;

namespace YourModNamespace
{
    public class YourModSystem : ModSystem
    {
        public override void Start(ICoreAPI api)
        {
            base.Start(api);

            string targetModId = "targetmodid";

            CompatibilityManager.RegisterHandler(targetModId, 100, () =>
            {
                // Compatibility logic for the target mod
                api.Logger.Notification($"Compatibility handler for '{targetModId}' executed.");
            }, "Ensures compatibility with Target Mod.");
        }
    }
}
```

In this example:

- `targetModId`: The Mod ID of the mod you're targeting.

- `100`: The priority of the handler. Higher values indicate higher priority.

- The lambda function contains the compatibility logic to be executed if the target mod is present.

- The description provides context for the handler's purpose.

## **Processing Compatibility Handlers**

After registering handlers, CompatLib processes them based on the presence of the target mods. This is typically handled in the `StartServerSide` method.

### **Example: Processing Handlers**

```csharp
using Vintagestory.API.Common;
using Vintagestory.API.Server;

namespace YourModNamespace
{
    public class YourModSystem : ModSystem
    {
        public override void StartServerSide(ICoreServerAPI api)
        {
            base.StartServerSide(api);

            var modGroups = CompatibilityManager.GetRegistrations().GroupBy(r => r.TargetModId);
            foreach (var group in modGroups)
            {
                string modid = group.Key;
                if (ModChecker.IsModLoaded(api, modid))
                {
                    CompatibilityManager.ProcessHandlers(modid, api);
                }
                else
                {
                    api.Logger.Notification($"Mod '{modid}' not detected; skipping compatibility handlers.");
                }
            }
        }
    }
}
```

This code groups registered handlers by their target Mod ID and processes them if the corresponding mod is loaded.

## **Logging and Conflict Resolution**

CompatLib includes an `AnalyticsManager` to log conflicts and errors during compatibility handling. This aids in debugging and ensures smooth operation.

### **Example: Logging Conflicts**

```csharp
using Vintagestory.API.Common;

namespace CompatLib
{
    public static class AnalyticsManager
    {
        public static int ConflictCount { get; private set; } = 0;
        public static List<string> ConflictLogs { get; private set; } = new List<string>();

        public static void LogConflict(string message)
        {
            ConflictCount++;
            ConflictLogs.Add($"{DateTime.UtcNow}: {message}");
        }
    }
}
```

In this example, the `LogConflict` method records conflict messages along with a timestamp, incrementing the conflict count for monitoring purposes.

## **Best Practices**

- **Modular Handlers**: Develop separate handlers for each mod to maintain modularity and ease of maintenance.

- **Priority Management**: Assign appropriate priorities to handlers to control execution order, especially when multiple handlers target the same mod.

- **Comprehensive Logging**: Utilize the logging features to monitor compatibility processes and swiftly identify issues.

- **Community Collaboration**: Engage with other mod developers to share compatibility solutions and stay informed about potential conflicts.