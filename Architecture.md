com.acme.trade
│
├── domain/                         ─── no framework, no transport, no annotations* ───
│   ├── Trade.java                  DOMAIN ENTITY (identity + business methods)
│   ├── Money.java  Symbol.java     VALUE OBJECTS (immutable, records)
│   └── TradeBookedEvent.java       DOMAIN EVENT (record, business vocabulary)
│
├── application/                    ─── orchestration; Spring-light (@Service/@Transactional ok) ───
│   ├── port/in/
│   │   └── BookTradeUseCase.java       INPUT PORT (interface the inbound adapters call)
│   ├── port/out/
│   │   ├── TradeRepository.java        OUTPUT PORT — persistence (domain types only)
│   │   ├── TradeEventPublisher.java    OUTPUT PORT — messaging
│   │   ├── CustomerLookup.java         OUTPUT PORT — outbound HTTP
│   │   ├── DocumentStore.java          OUTPUT PORT — S3
│   │   └── ClientNotifier.java         OUTPUT PORT — outbound WebSocket
│   ├── BookTradeCommand.java           COMMAND / INPUT MODEL (record)
│   ├── TradeView.java                  QUERY RESULT / OUTPUT MODEL (record)
│   └── BookTradeService.java           implements BookTradeUseCase, calls out-ports
│
└── adapter/                        ─── ALL frameworks + transports + mappers live here ───
    ├── in/
    │   ├── rest/
    │   │   ├── TradeController.java        @RestController → calls BookTradeUseCase
    │   │   ├── BookTradeRequest.java       WIRE DTO in  (@JsonProperty, @Valid)
    │   │   ├── TradeResponse.java          WIRE DTO out
    │   │   └── TradeRestMapper.java        Request→Command, TradeView→Response
    │   ├── kafka/
    │   │   ├── TradeKafkaListener.java     @KafkaListener → calls a use case
    │   │   ├── TradeKafkaInbound.java      WIRE MSG (Avro/JSON shape)
    │   │   └── TradeKafkaInMapper.java     WIRE MSG → Command
    │   ├── mq/
    │   │   ├── TradeJmsListener.java       @JmsListener → calls a use case
    │   │   └── TradeJmsInMapper.java
    │   └── ws/
    │       ├── TradeWsController.java      @MessageMapping → calls a use case
    │       └── TradeWsInMapper.java
    └── out/
        ├── persistence/
        │   ├── TradeJpaAdapter.java        implements TradeRepository (the PORT)
        │   ├── TradeJpaRepository.java     extends JpaRepository  ← the Spring one
        │   ├── TradeJpaEntity.java         PERSISTENCE MODEL (@Entity @Table @Column)
        │   └── TradeJpaMapper.java         Trade ↔ TradeJpaEntity
        ├── messaging/
        │   ├── KafkaPublisherAdapter.java  implements TradeEventPublisher
        │   ├── TradeKafkaOutbound.java     WIRE MSG out (only if ≠ domain event)
        │   └── TradeKafkaOutMapper.java    TradeBookedEvent → wire msg
        ├── http/
        │   ├── CustomerHttpAdapter.java    implements CustomerLookup
        │   ├── CustomerResponse.java       WIRE DTO from remote svc
        │   └── CustomerHttpMapper.java     CustomerResponse → domain Customer
        ├── s3/
        │   └── S3StorageAdapter.java       implements DocumentStore
        └── ws/
            └── WsPushAdapter.java          implements ClientNotifier
