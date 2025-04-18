## Benefits of a High-Level Sequence Diagram
This sequence diagram illustrates the core flow and the interaction between key system components or actors over time. It’s especially useful in the early stages of planning or pitching a system.

```mermaid
sequenceDiagram
    participant User
    participant MobileApp
    participant SmartMeter
    participant Backend
    participant PaymentGateway
    participant NotificationSystem

    SmartMeter->>Backend: Send usage & balance data
    Backend->>MobileApp: Update dashboard (usage + credit)
    MobileApp->>User: Display real-time data

    User->>MobileApp: Initiates top-up
    MobileApp->>PaymentGateway: Send payment request
    PaymentGateway-->>Backend: Confirm payment
    Backend->>SmartMeter: Update credit balance
    Backend->>NotificationSystem: Trigger success notification
    NotificationSystem-->>User: SMS/push: "Top-up successful"
```

We use sequence diagrams in our modelling processes for clarity in the flow process, stakeholder alignment, scope definition, foundation for technical design and improved team collaboration.
