# Spring AI Chat - Memory

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Spring AI Chat](../spring-ai-chat-component.md)

A language model remembers nothing. To have a conversation, each question must come with what was said before. With a _session_, the component keeps the conversation, and sends it along.

## Example

This route answers questions over HTTP, and knows what the same user said before:

**Java**

```java
from("platform-http:/chat")
    .convertBodyTo(String.class)
    .setHeader("CamelSpringAiChatConversationId", simple("${header.user}"))
    .to("spring-ai-chat:shop?sessionService=#sessionService");
```

**XML**

```xml
<route>
  <from uri="platform-http:/chat"/>
  <convertBodyTo type="String"/>
  <setHeader name="CamelSpringAiChatConversationId">
    <simple>${header.user}</simple>
  </setHeader>
  <to uri="spring-ai-chat:shop?sessionService=#sessionService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/chat
      steps:
        - convertBodyTo:
            type: String
        - setHeader:
            name: CamelSpringAiChatConversationId
            expression:
              simple:
                expression: "${header.user}"
        - to:
            uri: spring-ai-chat:shop
            parameters:
              sessionService: "#sessionService"
```

The sessions are kept by a bean. This one keeps them in memory, for a first try:

**Java**

```java
@BindToRegistry("sessionService")
public SessionService sessionService() {
    return DefaultSessionService.builder()
        .sessionRepository(InMemorySessionRepository.builder().build())
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="sessionService" type="org.springframework.ai.session.SessionService"
        scriptLanguage="groovy">
    <script>
      import org.springframework.ai.session.*

      DefaultSessionService.builder()
        .sessionRepository(InMemorySessionRepository.builder().build())
        .build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: sessionService
      type: org.springframework.ai.session.SessionService
      scriptLanguage: groovy
      script: |
        import org.springframework.ai.session.*

        DefaultSessionService.builder()
          .sessionRepository(InMemorySessionRepository.builder().build())
          .build()
```

Say who you are, and ask for it:

```bash
curl -H 'user: anna' -d 'My name is Anna' http://localhost:8080/chat
curl -H 'user: anna' -d 'What is my name?' http://localhost:8080/chat
```

The second answer has the name. With `user: bob`, the model does not know it.

-   **Without the header `CamelSpringAiChatConversationId`, there is no memory**, and also no error
    
-   Set the header before each call. The model for the route is set up as on the page of [Spring AI Chat](../spring-ai-chat-component.md#_configuring_the_chatmodel)
    

> **Caution**
> Who knows the ID of a conversation can read it, by asking the model. The example trusts a header of the caller, which is only good for a first try. In a real application, take the ID from the login of the user.

## Keep Conversations in a Database

In Spring Boot, add this starter. With a `DataSource`, it makes the bean for you, and the component finds it:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
```

A session ends after 60 days, or after the time in `spring.ai.session.time-to-live`. But nothing removes it from the database. Do this yourself, for example once in an hour:

_Java-only: remove the sessions that have ended_

```java
@Autowired
SessionService sessionService;

public void configure() {
    from("timer:cleanup?period=1h")
        .process(e -> sessionService.deleteExpiredSessions(Instant.now()));
}
```

## How Much the Model Gets

With each question, the last 20 messages go to the model. You pay for them each time. Set another number with `sessionMessageWindow`, or `0` for the whole conversation:

**Java**

```java
from("direct:chat")
    .setHeader("CamelSpringAiChatConversationId", simple("${header.user}"))
    .to("spring-ai-chat:shop?sessionService=#sessionService"
        + "&sessionMessageWindow=6");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <setHeader name="CamelSpringAiChatConversationId">
    <simple>${header.user}</simple>
  </setHeader>
  <to uri="spring-ai-chat:shop?sessionService=#sessionService&amp;
           sessionMessageWindow=6"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - setHeader:
            name: CamelSpringAiChatConversationId
            expression:
              simple:
                expression: "${header.user}"
        - to:
            uri: spring-ai-chat:shop
            parameters:
              sessionService: "#sessionService"
              sessionMessageWindow: 6
```

The session still keeps all messages. To also shorten the session, make the advisors yourself, and name them with `advisors` in place of `sessionService`:

_Java-only: a session that is cut to the last 10 questions and answers, each time it has 20_

```java
@BindToRegistry("sessionAdvisors")
public List<Advisor> sessionAdvisors(SessionService sessionService) {
    return SessionAdvisors.builder(sessionService)
        .compaction(new TurnCountTrigger(20),
            WindowCompactionStrategy.builder().lastTurns(10).build())
        .build();
}

public void configure() {
    from("direct:long")
        .to("spring-ai-chat:shop?chatModel=#chatModel&advisors=#sessionAdvisors");
}
```

With these advisors, a call without the header `CamelSpringAiChatConversationId` fails. See [Sessions](https://docs.spring.io/spring-ai/reference/api/session.html) in the documentation of Spring AI for more ways.

## Find Old Messages by Their Meaning

With a vector store, the model does not get the last messages, but those that fit to the question. This is for long conversations, where something from weeks ago can matter:

**Java**

```java
from("direct:longterm")
    .setHeader("CamelSpringAiChatConversationId", simple("${header.user}"))
    .to("spring-ai-chat:shop?vectorStore=#docsStore"
        + "&chatMemoryVectorStore=#memoryStore");
```

**XML**

```xml
<route>
  <from uri="direct:longterm"/>
  <setHeader name="CamelSpringAiChatConversationId">
    <simple>${header.user}</simple>
  </setHeader>
  <to uri="spring-ai-chat:shop?vectorStore=#docsStore&amp;
           chatMemoryVectorStore=#memoryStore"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:longterm
      steps:
        - setHeader:
            name: CamelSpringAiChatConversationId
            expression:
              simple:
                expression: "${header.user}"
        - to:
            uri: spring-ai-chat:shop
            parameters:
              vectorStore: "#docsStore"
              chatMemoryVectorStore: "#memoryStore"
```

-   Make two `VectorStore` beans, as on the page of [Spring AI Vector Store](../spring-ai-vector-store-component.md): `docsStore` for your documents, and `memoryStore` only for the messages. Name both on the endpoint
    
-   All conversations are in `memoryStore`, so it must be able to filter by metadata
    
-   `topK` is how many old messages go to the model, by default 5
    
-   `sessionService` wins when both are set
    

## The Old ChatMemory

Spring AI 2.1 has deprecated `ChatMemory`, and with it the option `chatMemory`. It still works. Use `sessionService` in new routes. When you change an application, the old conversations stay behind, and each session begins empty.

> **Note**
> The model starters of Spring Boot make a `ChatMemory` bean, and the component uses it when there is no `SessionService`. So a route in Spring Boot has a memory as soon as you set the header, but only until the next restart.

When your own `chatClient` has a memory advisor, the conversation is stored twice, as the component adds a second one. Then set `autowiredEnabled=false` on the component.