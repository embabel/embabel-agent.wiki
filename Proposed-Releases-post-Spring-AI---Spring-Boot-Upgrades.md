 ---
 ** 2.0.1** (10 open)

  - #1799 Rationalize Thinking in Streaming mode
  - #1790 Rationalise Thinking Prompt Behavior
  - #1900 supportsStreaming() sends a live prompt to the provider on every call
  - #1889 LLM roles should resolve through an SPI to a materialized LlmService, not a static role→model map
  - #1811 DeepSeek/GoogleGenAi: wire core. retry RetryTemplate to avoid model-level double-retry
  - #1834 Two agents using the same goal name: one goal is silently dropped
  - #1741 Improve warning message when Agent does not meet criteria to register
  - #1898 Promote SwitchableEmbeddingService and the reindex flow into the framework
  - #1899 BYOK: a model-name typo is indistinguishable from an absent key at startup
  - #1897 Collapse the duplicated blank-API-key check onto requireUsableApiKey

 ** 2.0.2** (6 open)

  - #1610 Feature request: OpenAI Responses API support
  - #1796 Method with AchieveGoal annotation but without Action annotation is not throwing expected exception
  - #555 Raise event on LLM failure
  - #195 Action should be able to specify delay policy
  - #334 Improve naming of generated actions using pattern functions
  - #1731 JinjavaTemplateRenderer enables nested interpretation — template injection when interpolating untrusted text

  **2.0.3 **(5 open)

  - #1813 createObject with Google GenAI thinking fails: answer JSON never selected from multi-part response
  - #1810 Z.ai: restore reasoning/thinking control via OpenAI-compatible reasoning_content
  - #1716 Make thinking-content available in both blocking and streaming calls through ThinkingResponse/StreamingEvent
  - #1884 VictoolsSchemaGenerator does not honor nested Jackson annotations for parameter serialization
  - #1822 ScriptTool cannot execute model-authored source

  **2.0.4 **(7 open)

  - #1550 Dynamic Handling of ConfirmationRequest and ConfirmationResponse
  - #1479 Allow dynamic tool registration / unregistration
  - #617 Action pruning fails to consider alternative paths
  - #1875 RFC: should Asset cover inbound user-supplied files (content access, media type, durability)?
  - #1821 No durable storage or restoration for Assets produced during a conversation
  - #78 Enrich ProcessOptions with QoS
  - #1211 Creating an initializer for Embabel

**  2.0.5** (6 open)

  - #1868 Guardrails — MLCommons Safety Standards Generalization
  - #1585 Design: Capability-based model abstraction
  - #309 Support for metadata at individual tool level
  - #1739 Add Oracle RAG Module / Project
  - #1720 Upgrade to Spring Shell 4.x
  - #1033 Create GitHub Action to automate Maven Central deployment

  **2.0.6 **(7 open)

  - #978 Add validation mechanism that does not require JSR-380 annotations
  - #1756 Evolving Mode
  - #179 StuckHandler that can look at potential next steps
  - #47 Support more than one unknown condition
  - #42 Multimodal output support
  - #1692 Add AI-coding-agent friendly docs entrypoints such as llms.txt
  - #325 Add FileToolStats

  **2.0.7 **(7 open)

  - #302 Semantic validation of FormSubmission
  - #355 Move Kotlin DSL chain/aggregate APIs onto same workflow builder as Java
  - #64 Kotlin DSL improvements
  - #706 Support defaults for form binding
  - #660 Equivalent of FormBindingRequest for dynamic schema types
  - #312 Web endpoint taking payload to kick off agentic flow
  - #301 Web form binding

  **2.0.8 **(3 open)

  - #818 Spring Security integration
  - #580 Conform to new A2A TCK
  - #435 Implement A2A client

  ---
  Ongoing: #29 Maintain proper test coverage
