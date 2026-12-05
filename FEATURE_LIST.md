# Helena — Feature List

> Consolidated feature inventory for the fresh Helena repository. This records the product direction agreed in planning conversations. See [PROJECT_SPECIFICATION.md](PROJECT_SPECIFICATION.md) for detailed behaviour, boundaries, architectural guidance, and delivery order.

## 1. Identity and experience
- Helena is a persistent, personality-led AI desktop companion, not merely a chatbot or command launcher.
- She maintains a recognizable identity and consistent conversational presence.
- She is available throughout normal computer use and can participate naturally.
- She is proactive when there is a genuinely useful opportunity, but must not become intrusive.
- She communicates uncertainty honestly and asks for confirmation when unsure about an action or decision.

## 2. Desktop application
- The desktop application is the first major deliverable; build it before the operating system.
- Background-capable operation.
- Persistent system-tray icon.
- Closing the main window normally hides/minimizes Helena to the tray instead of terminating the application.
- An explicit exit attempt prompts the user to confirm before shutdown.
- Planned Windows distribution through a conventional `.exe` installer that automates required setup.
- Architecture should allow deeper integration with a future Helena OS.

## 3. 3D desktop character
- Real-time 3D character with visible depth; not a static flat image.
- Persistent desktop presence.
- Continuous, subtle idle animation.
- Facial expressions and context-sensitive reactions.
- Animation states for listening, thinking, speaking, idle, and other interaction states.
- Can move around the desktop independently and choose a sensible position.
- Can resize/adapt to the situation.
- Click-through desktop mode.
- When clicked through, she should react with an expression where the platform makes this technically possible.
- Should feel alive without obstructing or distracting from normal work.

## 4. Listening and interaction
- Listening/availability can start with the application.
- Wake-word support.
- Dedicated wake-key/hotkey support.
- Both wake mechanisms should be available.
- Natural voice interaction and conventional desktop interaction.
- Proactive ability to notice appropriate opportunities to join a conversation.
- Clear distinction between passive availability and active interaction.
- User controls to mute, pause, disable, and resume listening.
- Ask for confirmation whenever intent or consequences are uncertain.

## 5. AI model and runtime
- Prefer one primary local model at a time rather than multiple large models loaded concurrently.
- Keep the selected model ready when hardware resources permit.
- Inspect hardware specifications and runtime capabilities.
- Automatically test compatible model/runtime candidates and choose a sensible fit.
- Discover and recommend potentially better models over time.
- Test alternatives in a controlled manner before recommending a switch.
- Manage CPU, GPU, VRAM, and system RAM carefully.
- Where the runtime supports it, move/offload model work from VRAM into system RAM when demanding applications need GPU memory.
- Make model management largely automatic while keeping important choices visible and controllable.

## 6. Privacy and local-first operation
- Privacy-sensitive information and processing stay local by default wherever practical.
- Major or sensitive decisions stay local.
- Core companion functionality should remain useful offline.
- Explain when a request needs internet access or an external service.
- Never silently send private content to cloud services.
- Make local/cloud boundaries and permissions understandable.

## 7. Memory and knowledge
- Persistent long-term memory across sessions.
- Obsidian is the preferred direction for the long-term memory/knowledge system.
- Organize useful knowledge rather than relying only on unstructured conversation transcripts.
- Retrieve relevant context from prior interactions when it genuinely helps.
- Memory should be inspectable and user-controlled.
- Keep the memory backend modular and capable of evolving.

## 8. Operating system direction
- Use CachyOS as the initial foundation for the future Helena OS.
- Prefer modifying and removing unnecessary CachyOS components over building a distribution and installer from scratch.
- Reuse the CachyOS installer and proven system infrastructure where practical.
- Remove components only after understanding dependencies and consequences.
- Preserve useful stability, hardware support, updates, and recovery mechanisms.
- Build the desktop application first; OS customization comes later.

## 9. Engineering principles
- Build in small, testable phases.
- Prefer mature, maintainable infrastructure over unnecessary reinvention.
- Keep avatar, desktop shell, audio, model runtime, memory, actions, and OS integration modular.
- Distinguish finalized product direction from exploratory ideas and unresolved technical choices.
- Treat privacy, security, resource use, reliability, accessibility, and recovery as core requirements.

## 10. Ideas to explore, not yet locked decisions
- More sophisticated proactive/context awareness.
- Advanced character movement and context-sensitive animation.
- Automated model discovery and benchmarking improvements.
- Deeper Obsidian knowledge organization and memory workflows.
- Deeper integration between Helena and the future operating system.

These exploratory ideas should be researched and validated before becoming hard requirements.
