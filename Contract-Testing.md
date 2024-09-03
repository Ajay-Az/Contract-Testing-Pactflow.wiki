Contract-Testing-Pactflow:

1. Bi-Directional Contract Testing:
--> Bi-Directional Contract Testing is a type of static contract testing where two contracts - one representing consumer expectations, and another representing the provider's capability - are compared to ensure they are compatible.

Teams generate a consumer contract from a mocking tool (such as Pact or Wiremock) and API providers verify a provider contract (such as an OAS) using a functional API testing tool (such as ReadyAPI). PactFlow then statically compares the contracts down to the field level to ensure compatibility.

Bi-Directional Contract Testing (BDCT) allows you to "upgrade" your existing tools into a powerful contract-testing solution. It simplifies adoption and reduces contract testing implementation time across your architecture.

BDCT is a feature exclusive to PactFlow and is not available in the Pact OSS project.

2. When to use:
--> Here is an at-a-glance view of the key differences in approaches to achieve the benefits of contract testing.

This is not intended as an overall guide to a comprehensive testing strategy and ignores the differences in value of each approach outside the scope of contract testing.

Difference between Consumer Driven Contract Testing and Bi-Directional Contract Testing:
--> E2E testing:
    Consumer Driven Contract Testing: Consumer driven contract testing (for example, Pact, Spring Cloud Contract)
    Bi-Directional Contract Testing: Specification or code generated contract tests (for example, OAS, Postman Collections, Wiremock, Mountebank, 
    GraphQL, Protobuf)
--> The highest cost and maintenance, with the best guarantees:
    Consumer Driven Contract Testing: Strongest contract-testing outcomes but comes with a learning curve.
    Bi-Directional Contract Testing: Weaker guarantees than CDC but decouples teams and can be used with third parties/unknown consumers.
--> To supplement CDC and functional tests:
    Consumer Driven Contract Testing: Use case: Green fields projects.
                                                Author: Developer/SDET
                                                Context: When there is good buy-in from teams.
                                                When code is accessible (white-box testing mode).
                                                When stronger guarantees are warranted.
    Bi-Directional Contract Testing: Use case: Retrofitting contract-tests onto existing systems
                                               API Gateways
                                               3rd Party API Testing
                                               Contract first / API first workflows
                                               Author: Anyone (Developers, Testers)
                                               Context: When you can’t do Pact or code-based contract tests for example,
                                                        black-box testing required or no access to code.
                                               When you can BYO tools and extract further value from existing investments

Terminologies:
--> Consumer: An application uses the functionality or data from another application to do its job. For applications that use HTTP, the consumer is always the application that initiates the HTTP request (for example, the web front end), regardless of the direction of data flow. For applications that use queues, the consumer is the application that reads the message from the queue.
--> Provider: An application (often called a service) that provides functionality or data for other applications to use, often via an API. For HTTP applications, the provider is the application that returns the response. For applications that use queues, the provider (also called the producer) is the application that writes the messages to the queue.
--> A consumer contract is a collection of interactions that describe how the Consumer expects the Provider to behave. Each Consumer will have its own unique consumer contract for each Provider.
--> A provider contract specifies the Provider's capability. It will take the form of an OpenAPI document.
--> Cross-contract validation or contract comparison: the process by which PactFlow confirms that the consumer contract is a valid subset of a provider contract. For example, it will ensure that all request/responses defined in a pact file and valid resources and match the schemas in a provider OAS file.


