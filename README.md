1. What are the key differences between unary, server streaming, and bi-directional streaming
RPC (Remote Procedure Call) methods, and in what scenarios would each be most suitable?
2. What are the potential security considerations involved in implementing a gRPC service in
Rust, particularly regarding authentication, authorization, and data encryption?
3. What are the potential challenges or issues that may arise when handling bidirectional
streaming in Rust gRPC, especially in scenarios like chat applications?
4. What are the advantages and disadvantages of using the
tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?
5. In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity,
promoting maintainability and extensibility over time?
6. In the MyPaymentService implementation, what additional steps might be necessary to
handle more complex payment processing logic?
7. What impact does the adoption of gRPC as a communication protocol have on the overall
architecture and design of distributed systems, particularly in terms of interoperability with
other technologies and platforms?
8. What are the advantages and disadvantages of using HTTP/2, the underlying protocol for
gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?
9. How does the request-response model of REST APIs contrast with the bidirectional streaming
capabilities of gRPC in terms of real-time communication and responsiveness?
10. What are the implications of the schema-based approach of gRPC, using Protocol Buffers,
compared to the more flexible, schema-less nature of JSON in REST API payloads?

1. Unary is one request, one response. Server streaming sends a stream of responses for a single request. Bidirectional streaming allows both sides to stream data concurrently. Use cases: simple fetch, live data, chat collaboration.
2. Use TLS, ideally mTLS. authenticate and authorize with tokens. validate inputs. harden config. audit logs and rotation of secrets.
3. Maintaining message order, backpressure, cancellation, error propagation, memory growth, and clean shutdown.
4. Easy to connect with tokio and async streams. good backpressure. but watch buffering, lifecycle, and error handling.
5. Modularize proto, service logic, and utilities. define clear interfaces. separate concerns. use traits and generic adapters. central error handling.
6. input validation, idempotency keys, gateway integration, retries/backoff, mapping errors to statuses, logging/tracing.
7. better cross language operability, strong contracts, easier service. but adds TLS, gateway, and observability requirements.
8. HTTP/2 supports multiplexing and streaming. REST HTTP/1.1 is simpler and widely supported. REST with WebSocket exists but is separate.
9. REST is request-response. gRPC supports real time bidirectional streaming with lower latency for streaming scenarios.
10. Protobuf enforces a schema, is compact and fast. JSON is flexible and human friendly but larger and looser.
 
