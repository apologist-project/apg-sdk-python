# Reference
## Chat
<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">list_chat_completions</a>(...) -> ListChatCompletionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of chat completions (prompts) for the agent, with applied tags expanded as { id, name } and share metadata.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.list_chat_completions(
    traceparent="00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**agent_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**channel_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**bible_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**cached:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**client:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**config_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**conversation_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**device_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**flagged:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**favorited:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — A 2-letter code, a 3-letter code, or a locale. Matched as the stored tag.
    
</dd>
</dl>

<dl>
<dd>

**liked:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**session_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**min_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**traceparent:** `typing.Optional[str]` — W3C Trace Context parent. When present, the Agent continues this trace for the request. Applies to all `/api/v1` endpoints.
    
</dd>
</dl>

<dl>
<dd>

**tracestate:** `typing.Optional[str]` — Optional W3C tracestate associated with traceparent.
    
</dd>
</dl>

<dl>
<dd>

**baggage:** `typing.Optional[str]` — Optional W3C baggage. Prompt text is never copied onto spans.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">create_chat_completion</a>(...) -> ChatCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a chat completion using the agent's configured model. Supports both streaming and non-streaming responses.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.create_chat_completion(
    traceparent="00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**traceparent:** `typing.Optional[str]` — W3C Trace Context parent. When present, the Agent continues this trace for the request. Applies to all `/api/v1` endpoints.
    
</dd>
</dl>

<dl>
<dd>

**tracestate:** `typing.Optional[str]` — Optional W3C tracestate associated with traceparent.
    
</dd>
</dl>

<dl>
<dd>

**baggage:** `typing.Optional[str]` — Optional W3C baggage. Prompt text is never copied onto spans.
    
</dd>
</dl>

<dl>
<dd>

**audio:** `typing.Optional[typing.Dict[str, typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**frequency_penalty:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**logit_bias:** `typing.Optional[typing.Dict[str, typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**logprobs:** `typing.Optional[ChatCompletionRequestLogprobs]` 
    
</dd>
</dl>

<dl>
<dd>

**top_logprobs:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**max_completion_tokens:** `typing.Optional[int]` — Output-token cap for this request. An API key may set this above the agent's Max Output Tokens. The value cannot exceed the model's maximum. Requests without an API key keep the agent's Max Output Tokens.
    
</dd>
</dl>

<dl>
<dd>

**max_tokens:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**num_sources:** `typing.Optional[int]` — Retrieval-source cap for this request. Replaces the responder's Max Sources. 0 includes no sources, including sources carried forward from earlier turns. Omit this field to keep the responder setting.
    
</dd>
</dl>

<dl>
<dd>

**messages:** `typing.Optional[typing.List[ChatMessage]]` — Chat messages in OpenAI format. Required when `prompt` is omitted.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[ChatCompletionRequestMetadata]` 
    
</dd>
</dl>

<dl>
<dd>

**modalities:** `typing.Optional[typing.List[typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**n:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**parallel_tool_calls:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**prediction:** `typing.Optional[typing.Dict[str, typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**presence_penalty:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**prompt:** `typing.Optional[str]` — User text to complete. Required when `messages` is omitted.
    
</dd>
</dl>

<dl>
<dd>

**reasoning_effort:** `typing.Optional[ChatCompletionRequestReasoningEffort]` 
    
</dd>
</dl>

<dl>
<dd>

**verbosity:** `typing.Optional[ChatCompletionRequestVerbosity]` 
    
</dd>
</dl>

<dl>
<dd>

**response_format:** `typing.Optional[ChatCompletionRequestResponseFormat]` 
    
</dd>
</dl>

<dl>
<dd>

**seed:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**service_tier:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**stop:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**store:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**stream:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**stream_options:** `typing.Optional[typing.Dict[str, typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**top_p:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**tools:** `typing.Optional[typing.List[typing.Any]]` — OpenAI-compatible function tool definitions. Passed through to the model as declaration-only tools (the client executes them and returns role=tool messages).
    
</dd>
</dl>

<dl>
<dd>

**tool_choice:** `typing.Optional[ChatCompletionRequestToolChoice]` 
    
</dd>
</dl>

<dl>
<dd>

**user:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">like_completion</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the like status of a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.like_completion(
    id="id",
    liked=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**liked:** `bool` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">flag_completion</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the flagged status of a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.flag_completion(
    id="id",
    flagged=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**flagged:** `bool` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">feedback_completion</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds user feedback to a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.feedback_completion(
    id="id",
    feedback="feedback",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**feedback:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">share_completion</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a share record for a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.share_completion(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**conversation_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**session_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">scrub_completion</a>(...) -> ScrubCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces this chat completion's message-adjacent text with a placeholder. Conversation rows, identifiers, likes, flags, and analytics identity stay in place. Repeat calls finish leftover rows.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.scrub_completion(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The numeric id or UUID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">anonymize_completion</a>(...) -> AnonymizeCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redacts detected personal data in this chat completion's message-adjacent text with regex, then an optional hosted redaction service when the Agent has that option on. Conversation rows, identifiers, likes, flags, and analytics identity stay in place. Repeat calls finish leftover rows and skip text that is already redacted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.anonymize_completion(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The numeric id or UUID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.chat.<a href="src/apologist/chat/client.py">get_chat_completion</a>(...) -> GetChatCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single chat completion (prompt) by numeric id or UUID, including applied tags, guardrail/cta metadata, share metadata, and automation results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.chat.get_chat_completion(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The numeric id or UUID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Corpus
<details><summary><code>client.corpus.<a href="src/apologist/corpus/client.py">search_corpus</a>(...) -> SearchCorpusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Performs a semantic search across the agent's corpus of knowledge
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.corpus.search_corpus(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**filters:** `typing.Optional[CorpusSearchRequestFilters]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.corpus.<a href="src/apologist/corpus/client.py">log_corpus_view</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a user viewed a specific corpus item
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.corpus.log_corpus_view(
    model="model",
    id="id",
    prompt_id="prompt_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.corpus.<a href="src/apologist/corpus/client.py">log_corpus_impression</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a corpus item was shown to a user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.corpus.log_corpus_impression(
    model="model",
    id="id",
    prompt_id="prompt_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.corpus.<a href="src/apologist/corpus/client.py">log_corpus_referral_redirect</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records a referral for a corpus item and, when a `url` is supplied, issues a 302 redirect to it. Without a `url`, responds with a success message. Requires either the search API entitlement or a signed `browser_key` cookie.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.corpus.log_corpus_referral_redirect(
    model="model",
    id="id",
    prompt_id="prompt_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The numeric ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — URL-encoded destination to redirect to after logging the referral.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.corpus.<a href="src/apologist/corpus/client.py">log_corpus_referral</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a user was referred to a corpus item
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.corpus.log_corpus_referral(
    model="model",
    id="id",
    prompt_id="prompt_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluators
<details><summary><code>client.evaluators.<a href="src/apologist/evaluators/client.py">list_evaluations</a>(...) -> ListEvaluationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of evaluations for the evaluator, scoped to the requesting agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.evaluators.list_evaluations(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID or key of the evaluator
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**min_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**min_duration:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_duration:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**min_score:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_score:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**passed:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**benchmark:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**benchmark_run_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**benchmark_question_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="src/apologist/evaluators/client.py">evaluate_content</a>(...) -> EvaluateContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs an evaluation on the provided content using the specified evaluator
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.evaluators.evaluate_content(
    id="id",
    content="content",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID or key of the evaluator
    
</dd>
</dl>

<dl>
<dd>

**content:** `EvaluatorRequestContent` — Text to evaluate, an array of strings, or chat messages.
    
</dd>
</dl>

<dl>
<dd>

**frequency_penalty:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**confidence_threshold:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**presence_penalty:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**reasoning_effort:** `typing.Optional[EvaluatorRequestReasoningEffort]` 
    
</dd>
</dl>

<dl>
<dd>

**verbosity:** `typing.Optional[EvaluatorRequestVerbosity]` 
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**top_p:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**variables:** `typing.Optional[typing.Dict[str, typing.Optional[str]]]` — Flat string key/value pairs substituted into `{key}` placeholders in the evaluator prompt. Reserved keys (`options`, `option_descriptions`, `criteria`) cannot be overridden. Not persisted; omitted from the response.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="src/apologist/evaluators/client.py">get_evaluation</a>(...) -> GetEvaluationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single evaluation for the evaluator, scoped to the requesting agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.evaluators.get_evaluation(
    id="id",
    evaluation_id="evaluationId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id or key of the evaluator
    
</dd>
</dl>

<dl>
<dd>

**evaluation_id:** `str` — The id or UUID of the evaluation
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## CTAs
<details><summary><code>client.ct_as.<a href="src/apologist/ct_as/client.py">match_ctas</a>(...) -> MatchCtasResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds matching CTAs based on conversation context, user, session, device, or messages
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.ct_as.match_ctas()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**client:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[CtaMatchRequestLanguage]` — Language code, `auto` to detect from the prompt, or a language id. A numeric string is a code.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**messages:** `typing.Optional[typing.List[ChatMessage]]` — Chat messages in OpenAI format.
    
</dd>
</dl>

<dl>
<dd>

**session:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**user:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**variables:** `typing.Optional[typing.Dict[str, typing.Optional[str]]]` — Flat string key/value pairs substituted into `{key}` placeholders in evaluator prompts run during CTA matching. Not persisted.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ct_as.<a href="src/apologist/ct_as/client.py">log_cta_click</a>(...) -> SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a user clicked on a specific CTA
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.ct_as.log_cta_click(
    id="id",
    prompt_id="prompt_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the CTA
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.<a href="src/apologist/users/client.py">list_users</a>(...) -> ListUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of users for the agent's team, with applied tags expanded as { id, name } and the persisted responder id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.users.list_users()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[str]` — Comma-separated tag ids.
    
</dd>
</dl>

<dl>
<dd>

**responder_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**min_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/apologist/users/client.py">list_user_flags</a>(...) -> ListUserFlagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of user flag definitions for the agent's team (all columns from user_flags), ordered by id ascending.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.users.list_user_flags()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/apologist/users/client.py">get_user</a>(...) -> GetUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single user by external id or internal id, with expanded tags and the persisted responder for the agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.users.get_user(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — The user's external id or internal id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/apologist/users/client.py">update_user</a>(...) -> UpdateUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a user's external_id and/or tags and upserts the persisted responder for the agent. Only provided fields are changed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.users.update_user(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — The user's external id or internal id
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Your external identifier for the user.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[UserUpdateRequestTagsItem]]` — Applied tags as a mix of existing tag ids and/or default-language tag names. Unknown ids or names are rejected. Tags are mirror-owned and never created here.
    
</dd>
</dl>

<dl>
<dd>

**responder_id:** `typing.Optional[int]` — Responder to persist for this user on the requesting agent. Must be active on the agent.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/apologist/users/client.py">scrub_user</a>(...) -> ScrubUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces this user's message-adjacent text with a placeholder. Conversation rows, identifiers, flags, and analytics identity stay in place. Repeat calls finish leftover rows.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.users.scrub_user(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — The user's external id or internal id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/apologist/users/client.py">anonymize_user</a>(...) -> AnonymizeUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redacts detected personal data in this user's message-adjacent text with regex, then an optional hosted redaction service when the Agent has that option on. Conversation rows, identifiers, flags, and analytics identity stay in place. Repeat calls finish leftover rows and skip text that is already redacted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.users.anonymize_user(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — The user's external id or internal id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Benchmarks
<details><summary><code>client.benchmarks.<a href="src/apologist/benchmarks/client.py">list_benchmark_runs</a>(...) -> ListBenchmarkRunsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of runs for a benchmark, scoped to the requesting agent. Each run carries nested evaluators, questions, and a flat evaluations array.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.benchmarks.list_benchmark_runs(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id or key of the benchmark
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**min_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_timestamp:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**min_duration:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_duration:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**min_score:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_score:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**passed:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**min_responses:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**max_responses:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.benchmarks.<a href="src/apologist/benchmarks/client.py">run_benchmark</a>(...) -> typing.Dict[str, typing.Any]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Executes a benchmark run and returns the aggregated result with nested evaluators, questions, and a flat evaluations array. A run that cannot finish inside one request returns 202 with `completed_at` null and continues in the background. Poll Get a benchmark run until `completed_at` is set.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.benchmarks.run_benchmark(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id or key of the benchmark
    
</dd>
</dl>

<dl>
<dd>

**content:** `typing.Optional[BenchmarkRunRequestContent]` — Content to evaluate. Required when `source_id` is supplied.
    
</dd>
</dl>

<dl>
<dd>

**completion_id:** `typing.Optional[str]` — Completion UUID whose stored response should be evaluated.
    
</dd>
</dl>

<dl>
<dd>

**source_id:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**num_responses:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**use_question_variants:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**reasoning_effort:** `typing.Optional[BenchmarkRunRequestReasoningEffort]` 
    
</dd>
</dl>

<dl>
<dd>

**verbosity:** `typing.Optional[BenchmarkRunRequestVerbosity]` 
    
</dd>
</dl>

<dl>
<dd>

**score_threshold:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**value_threshold:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**top_p:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**frequency_penalty:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**presence_penalty:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.benchmarks.<a href="src/apologist/benchmarks/client.py">get_benchmark_run</a>(...) -> GetBenchmarkRunResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single benchmark run by id or UUID, scoped to the requesting agent, including nested evaluators, questions, and evaluations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.benchmarks.get_benchmark_run(
    id="id",
    run_id="runId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id or key of the benchmark
    
</dd>
</dl>

<dl>
<dd>

**run_id:** `str` — The id or UUID of the run
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agent
<details><summary><code>client.agent.<a href="src/apologist/agent/client.py">pause_agent</a>() -> PauseAgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pauses the agent globally and fans out pause transition messages to open conversations. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.agent.pause_agent()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent.<a href="src/apologist/agent/client.py">resume_agent</a>() -> ResumeAgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes the agent globally and fans out resume transition messages to open conversations. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.agent.resume_agent()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Conversations
<details><summary><code>client.conversations.<a href="src/apologist/conversations/client.py">list_conversations</a>(...) -> ListConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of conversations for the requesting agent, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.conversations.list_conversations()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversations.<a href="src/apologist/conversations/client.py">get_conversation</a>(...) -> GetConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single conversation by internal UUID or team-scoped external id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.conversations.get_conversation(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The conversation UUID or team-scoped external id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversations.<a href="src/apologist/conversations/client.py">pause_conversation</a>(...) -> PauseConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pauses the agent on a conversation identified by internal UUID or team-scoped external id. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.conversations.pause_conversation(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The conversation UUID or team-scoped external id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversations.<a href="src/apologist/conversations/client.py">resume_conversation</a>(...) -> ResumeConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes the agent on a conversation identified by internal UUID or team-scoped external id. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.conversations.resume_conversation(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The conversation UUID or team-scoped external id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Channels
<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">get_chatwoot_channel_status</a>(...) -> GetChatwootChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the Chatwoot channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.get_chatwoot_channel_status(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_chatwoot_webhook</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Chatwoot Agent Bot webhook events for the channel. Chatwoot owns the messaging inbox (Facebook, website widget, and others). This Agent replies through the Chatwoot API and maps native bot handoff to conversation pause/resume. Requests are verified via the `X-Chatwoot-Signature` HMAC-SHA256 header using the configured webhook secret unless an `api_key` is present and no secret is set. The route acknowledges immediately (Chatwoot times out in about 5 seconds) and processes events asynchronously.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient, ChatwootConversationMeta, ChatwootConversationMetaSender
from apologist.environment import ApologistAgentClientEnvironment
from apologist.channels import ChatwootWebhookPayloadAccount, ChatwootWebhookPayloadSender, ChatwootWebhookPayloadConversation, ChatwootWebhookPayloadConversationAccount

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_chatwoot_webhook(
    channel_id="91",
    chatwoot_signature="sha256=2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824",
    chatwoot_timestamp="1710000000",
    event="message_created",
    id=9001,
    content="Hello from Messenger",
    message_type="incoming",
    private=False,
    account=ChatwootWebhookPayloadAccount(
        id=7,
    ),
    sender=ChatwootWebhookPayloadSender(
        id=55,
        name="Pat",
        type="contact",
    ),
    conversation=ChatwootWebhookPayloadConversation(
        id=42,
        status="pending",
        account=ChatwootWebhookPayloadConversationAccount(
            id=7,
        ),
        meta=ChatwootConversationMeta(
            assignee_type="AgentBot",
            sender=ChatwootConversationMetaSender(
                id=55,
                name="Pat",
            ),
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**channel_id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**chatwoot_signature:** `typing.Optional[str]` — `sha256=` plus hex HMAC-SHA256 of `{timestamp}.{rawBody}` keyed with the Agent Bot webhook secret. Required when the webhook URL does not include an api_key, and whenever a webhook secret is configured.
    
</dd>
</dl>

<dl>
<dd>

**chatwoot_timestamp:** `typing.Optional[str]` — Unix timestamp used in the HMAC payload.
    
</dd>
</dl>

<dl>
<dd>

**event:** `typing.Optional[str]` — Chatwoot event name. Incoming visitor messages use `message_created`. Staff takeover and assignment use conversation events such as `conversation_opened`, `conversation_status_changed`, and `conversation_updated`.
    
</dd>
</dl>

<dl>
<dd>

**id:** `typing.Optional[int]` — Message id on `message_*` events. Conversation display id on `conversation_*` events.
    
</dd>
</dl>

<dl>
<dd>

**content:** `typing.Optional[str]` — Message text. Present on message events. Empty or private notes are ignored.
    
</dd>
</dl>

<dl>
<dd>

**message_type:** `typing.Optional[str]` — Incoming visitor messages are `incoming` (or `0`). Staff replies are `outgoing` (or `1`).
    
</dd>
</dl>

<dl>
<dd>

**private:** `typing.Optional[bool]` — When true, the Agent ignores the message (Chatwoot private note).
    
</dd>
</dl>

<dl>
<dd>

**account:** `typing.Optional[ChatwootWebhookPayloadAccount]` 
    
</dd>
</dl>

<dl>
<dd>

**sender:** `typing.Optional[ChatwootWebhookPayloadSender]` — Present on message events.
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `typing.Optional[ChatwootWebhookPayloadConversation]` — Nested on message events. Conversation events send `id`, `status`, and `meta` at the top level instead.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Top-level conversation status on conversation events.
    
</dd>
</dl>

<dl>
<dd>

**meta:** `typing.Optional[ChatwootConversationMeta]` — Top-level conversation meta on conversation events.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">get_manychat_channel_status</a>(...) -> GetManychatChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the Manychat channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.get_manychat_channel_status(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_manychat_webhook</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives a Manychat External Request for the channel. Manychat owns the contact on Instagram, Messenger, WhatsApp, or Telegram. This Agent replies with Manychat sendContent. Requests are verified with `X-Manychat-Webhook-Secret` when a webhook secret is configured. Otherwise the webhook URL must include an `api_key`. The route acknowledges immediately and processes the message asynchronously. Empty text is ignored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_manychat_webhook(
    channel_id="91",
    manychat_webhook_secret="manychat-webhook-secret",
    subscriber_id=123456789,
    last_input_text="Hello from Manychat",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**channel_id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**manychat_webhook_secret:** `typing.Optional[str]` — Shared secret from the channel's Webhook Secret field. Required whenever that field is set, including when the URL already has an api_key.
    
</dd>
</dl>

<dl>
<dd>

**subscriber_id:** `typing.Optional[ManychatWebhookPayloadSubscriberId]` — Manychat subscriber id. The Agent stores this as the contact.
    
</dd>
</dl>

<dl>
<dd>

**last_input_text:** `typing.Optional[str]` — The contact's latest message. Empty text is ignored.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">get_discord_channel_status</a>(...) -> GetDiscordChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the Discord channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.get_discord_channel_status(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_discord_interaction</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Discord interaction callbacks for the channel. Requests are verified via Ed25519 signature headers; unsigned or invalid requests are rejected. Payload shape is defined by Discord.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_discord_interaction(
    id="id",
    signature_ed25519="x-signature-ed25519",
    signature_timestamp="x-signature-timestamp",
    request={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**signature_ed25519:** `str` — Discord request signature (hex).
    
</dd>
</dl>

<dl>
<dd>

**signature_timestamp:** `str` — Discord request timestamp.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Dict[str, typing.Any]` — Discord interaction payload.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">get_line_channel_status</a>(...) -> GetLineChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the LINE channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.get_line_channel_status(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_line_webhook</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives LINE Messaging API webhook events for the channel. Requests are verified via the `x-line-signature` HMAC-SHA256 (Base64) header using the channel secret unless an `api_key` is present. Payload shape is defined by LINE. The route acknowledges quickly and processes text `message` and `follow` events asynchronously.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_line_webhook(
    id="id",
    request={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Dict[str, typing.Any]` — LINE webhook payload (`destination` + `events`).
    
</dd>
</dl>

<dl>
<dd>

**line_signature:** `typing.Optional[str]` — Base64-encoded HMAC-SHA256 of the raw body keyed with the LINE channel secret. Required when the webhook URL does not include an api_key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">verify_facebook_webhook</a>(...) -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Handles the Meta webhook verification handshake, echoing `hub.challenge` when `hub.verify_token` matches the channel's configured token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.verify_facebook_webhook(
    id="id",
    hub_mode="subscribe",
    hub_verify_token="hub.verify_token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**hub_mode:** `VerifyFacebookWebhookRequestHubMode` 
    
</dd>
</dl>

<dl>
<dd>

**hub_verify_token:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**hub_challenge:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_facebook_message</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Facebook/Messenger (and Instagram-style) message events for the channel. Payload shape is defined by Meta.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_facebook_message(
    id="id",
    request={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Dict[str, typing.Any]` — Meta webhook payload.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">get_instagram_privacy_policy</a>(...) -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a static HTML privacy policy page for the Instagram integration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.get_instagram_privacy_policy(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_telegram_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Telegram bot update events for the channel. Non-message updates are acknowledged and ignored. Payload shape is defined by Telegram.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_telegram_update(
    id="id",
    request={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Dict[str, typing.Any]` — Telegram update payload.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_twilio_message</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives inbound Twilio messages for the channel as form-encoded data. Payload fields are defined by Twilio.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_twilio_message(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**body:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">verify_whats_app_webhook</a>(...) -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Handles the Meta WhatsApp Cloud API webhook verification handshake. Requires an `api_key` query parameter or `x-api-key` header, then echoes `hub.challenge` when `hub.verify_token` matches the channel's configured token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.verify_whats_app_webhook(
    id="id",
    hub_mode="subscribe",
    hub_verify_token="hub.verify_token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**hub_mode:** `VerifyWhatsAppWebhookRequestHubMode` 
    
</dd>
</dl>

<dl>
<dd>

**hub_verify_token:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**hub_challenge:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.channels.<a href="src/apologist/channels/client.py">receive_whats_app_message</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives WhatsApp Cloud API message events for the channel. Payload shape is defined by Meta. An `api_key` query parameter or `x-api-key` header is required. Signature verification via `x-hub-signature-256` is also required when the channel has an App Secret configured.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.channels.receive_whats_app_message(
    id="id",
    request={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Dict[str, typing.Any]` — WhatsApp Cloud API webhook payload (`entry` + `changes`).
    
</dd>
</dl>

<dl>
<dd>

**hub_signature256:** `typing.Optional[str]` — Meta `sha256=<hex>` HMAC of the raw body keyed with the WhatsApp App Secret. Required when the channel has an App Secret configured.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Shares
<details><summary><code>client.shares.<a href="src/apologist/shares/client.py">get_shared_messages</a>(...) -> GetSharedMessagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Public, unauthenticated read of the messages behind a share token. The token is the bearer capability and enforces tenant isolation against the host agent. An empty or invalid token yields an empty messages array.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apologist import ApologistAgentClient
from apologist.environment import ApologistAgentClientEnvironment

client = ApologistAgentClient(
    api_key="<value>",
    environment=ApologistAgentClientEnvironment.DEFAULT,
)

client.shares.get_shared_messages(
    token="token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `str` — The share token
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

