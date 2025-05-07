## ActionManager

A singleton “logger” MonoBehaviour that tracks player interactions, task progress, chat history, and idle time between tasks, then packages it all into an `UploadDataDTO` for `AIRequest` to send to [Chat-Service](https://github.com/vr4vet/chat-service/wiki)

---

### 🔧 Setup & Dependencies

* **Prefab:** `ActionManager`, located in `VR4VET/Components/ActionManager`
* **Required Components on the GameObject:**
  * `ActionManager.cs
  * `IdleTimer`
* **Also requires to function properly:**
  * Optional `Grabber` instances (for grab/release events)
  * A running Task system via `WatchManager` (defines `Task.Task`, `Task.Subtask`, `Task.Step`)
  * A chat/AI NPC implementation (to consume global chat logs)
  * A way to send the global chat logs (Handled by `AIRequest.cs` through `AIConversationController.cs`
  * Ideally [Chat-Service](https://github.com/vr4vet/chat-service/wiki) running on a server somewhere

---

### 🔔 Event Hooks

1. **Scene Changes**
   * Registers `SceneManager.sceneLoaded` → `OnSceneLoaded`
   * Writes `scene.name` into `_uploadData.scene_name`

2. **Grab & Release**
   * Finds **all** `Grabber` components in the scene at `OnEnable()`
   * Hooks `onAfterGrabEvent` → `OnGrabEvent(Grabbable grabbable)`
   * Hooks `onReleaseEvent` → `OnReleaseEvent(Grabbable grabbable)`

> **To add** e.g. UI-button events:
>
> * Register listeners in `OnEnable()`
> * Unregister in `OnDisable()`
> * Implement your handler methods on the same pattern.
***


---

### ✅ Task Tracking & Logging

* **Hierarchy:**
  
```
  Task.Task
   └─ Task.Subtask
       └─ Task.Step
  
```
* **Initialize:**
  Call `ActionManager.Instance.LogTaskHierarchy(List<Task.Task> tasks)` once a task list is ready.
* **Step Completion:**
  External task runner `WatchManager should calls:
  
```csharp
  ActionManager.Instance.LogStepCompletion(finishedStep);
  
```
* **Summary Generation:**
  * Call `ActionManager.Instance.TaskSummary()` (e.g. via in-VR Tablet UI button).
  * Generates `LatestSummary` (HTML-formatted string) with colored progress stats.

---

### 🗣️ Chat & AI Integration

* **Global Chat Logs:**
  * Add messages via `AddChatMessage(Message msg)`
  * Retrieve via `GetGlobalChatLogs()`
* **Message DTO:**
  
```csharp
  public class Message {
    public string role;    // e.g. "user" or "assistant"
    public string content;
  }
  
```
* **AI Functionality Toggle:**
  * Controlled by `SetToggleBool(bool)` / `GetToggleBool()`
  * Used by AI NPCs (e.g. “AIna” in ReceptionOutdoor scene) to determine if AI features are enabled

---

### ☁️ UploadData & Networking

* **Data Collector:**
  * All info is built into `_uploadData` (type `UploadDataDTO`)
  * Sent to `AIRequest` when conversing with an NPC
---

### 🧩 Customization & Extension

* **Recording Custom Actions:**
  
```csharp
  ActionManager.Instance.GetUploadData()
               .user_actions
               .Add("myCustomAction: details");
  // Optionally trim:
  // ActionManager.Instance.ShortenList(ActionManager.Instance.GetUploadData().user_actions, 20);
  
```

### 🧪 Debugging & Troubleshooting

* **Common Warnings:**
  * *“IdleTimer component not found…”* → add `IdleTimer` to prefab
  * *“Could not find step X”* → ensure `LogStepCompletion` is called with the correct `Step` instance
* **Resetting Logs for Tests:**
  
```csharp
  ActionManager.Instance.GetUploadData().user_actions.Clear();
  ActionManager.Instance.GetGlobalChatLogs().Clear();
  // or replace with new List<T>()
```