---
'expo-modules-jsi': major
'expo-modules-core': major
---

[iOS] Schedule work on the JavaScript thread without an Objective-C block, which makes each scheduled event and call faster. A host that creates its own runtime now passes a dispatch function with the signature `void (*)(void *scheduler, int priority, void *task, void (*taskFn)(void *task, int action))` to `AppContext.setRuntime(_:scheduler:dispatchTask:)` or `JavaScriptRuntime.init(unsafePointer:scheduler:dispatchTask:)`, which replace the variants with a `dispatch` argument. `expo::dispatchOnReactScheduler` has the new signature, and `expo::ScheduledTask` owns a task for a host scheduler. Rebuild frameworks that were prebuilt against an earlier version.
