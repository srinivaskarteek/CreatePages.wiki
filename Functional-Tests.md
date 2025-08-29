# Ops.FunctionalTests - Project Documentation

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Design](#architecture--design)
3. [Test Infrastructure](#test-infrastructure)
4. [Service Testing Patterns](#service-testing-patterns)
5. [Data Management](#data-management)
6. [Mocking Strategy](#mocking-strategy)
7. [Container Management](#container-management)
8. [Performance & Optimization](#performance--optimization)
9. [Security & Best Practices](#security--best-practices)
10. [Integration Points](#integration-points)
11. [Monitoring & Observability](#monitoring--observability)
12. [Deployment & CI/CD](#deployment--cicd)

---

## 🎯 Project Overview

### Purpose
The `Ops.FunctionalTests` project serves as the comprehensive functional testing suite for the Ops application, providing end-to-end validation of service behavior, API endpoints, and business logic in real-world scenarios.

### Scope
- **Functional Testing**: End-to-end service behavior validation
- **Integration Testing**: External service communication testing
- **API Testing**: Controller endpoint validation
- **Business Logic Testing**: Service method functionality verification
- **Infrastructure Testing**: Database, cache, and message queue operations

### Key Benefits
- **Early Bug Detection**: Catches integration issues before production
- **Regression Prevention**: Ensures changes don't break existing functionality
- **Documentation**: Tests serve as living documentation of system behavior
- **Confidence**: Provides confidence in deployment and releases
- **Development Speed**: Faster feedback loops during development

---

## 🏗️ Architecture & Design

### Test Architecture Overview

The functional testing architecture follows a layered approach that mirrors the production system while providing isolation and control for testing purposes.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        FUNCTIONAL TEST ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. Test Execution Layer                                                   │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│     │   Test      │    │    Test     │    │    Test     │                  │
│     │  Runner     │    │ Collections │    │  Fixtures   │                  │
│     └─────────────┘    └─────────────┘    └─────────────┘                  │
│           │                    │                    │                      │
│           └────────────────────┼────────────────────┼──────────────────────┘
│                                │                    │                      │
│  2. Test Infrastructure Layer                                                │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │                    Test Infrastructure Services                     │ │
│     │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │ │
│     │  │    Test     │  │    Test     │  │  Container  │  │  WireMock   │  │ │
│     │  │  Managers   │  │    Data     │  │Orchestrator │  │  Manager    │  │ │
│     │  │             │  │   Factory   │  │             │  │             │  │ │
│     │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
│                                │                    │                      │
│  3. Service Layer (Under Test)                                              │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │                        Business Services                             │ │
│     │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │ │
│     │  │ PendingEc   │  │   NoSqlDal  │  │    DAS      │  │   Kafka     │  │ │
│     │  │ RepOrder    │  │   Service   │  │   Helper    │  │  Producer   │  │ │
│     │  │   Flow      │  │             │  │  Service    │  │  Service    │  │ │
│     │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
│                                │                    │                      │
│  4. Infrastructure Layer                                                    │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │   MongoDB   │    │    Redis    │    │  WireMock   │    │    Kafka    │ │
│     │  Container  │    │  Container  │    │   Server    │    │  Container  │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  5. External Services (Mocked)                                                │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                    │
│     │     DAS     │    │   UiPath    │    │    Spot     │                    │
│     │   Service   │    │   Service   │    │   Manager   │                    │
│     └─────────────┘    └─────────────┘    └─────────────┘                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Test Architecture Principles

#### 1. **Isolation**
- Each test runs in isolation with clean state
- No shared state between test executions
- Independent test data and configurations

#### 2. **Realism**
- Tests use real infrastructure (containers)
- Minimal mocking of external dependencies
- Real database operations and HTTP calls

#### 3. **Maintainability**
- Clear separation of concerns
- Reusable test infrastructure
- Consistent patterns across test suites

#### 4. **Performance**
- Optimized container management
- Parallel test execution where possible
- Efficient resource cleanup

### Component Interaction Architecture

The following diagram shows how different components interact during test execution:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      COMPONENT INTERACTION FLOW                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Test Method                    Test Manager                                │
│     │                              │                                       │
│     ├─ Initialize Test Environment ─┤                                       │
│     │                              │                                       │
│     │                              ├─ Start Containers                      │
│     │                              │   ├─ Start MongoDB                     │
│     │                              │   ├─ Start Redis                       │
│     │                              │   └─ Start WireMock                    │
│     │                              │                                       │
│     ├─ Create Test Data ───────────┤                                       │
│     │                              │                                       │
│     │                              ├─ Insert Test Data                      │
│     │                              │                                       │
│     ├─ Configure Mock Responses ───┤                                       │
│     │                              │                                       │
│     │                              ├─ Setup Service Stubs                   │
│     │                              │                                       │
│     ├─ Execute Test Scenario ──────┤                                       │
│     │                              │                                       │
│     │                              ├─ Query Data                           │
│     │                              ├─ Call External Service                │
│     │                              ├─ Return Mock Response                 │
│     │                              ├─ Store/Retrieve Cache                 │
│     │                              │                                       │
│     ├─ Validate Results ───────────┤                                       │
│     │                              │                                       │
│     │                              ├─ Verify Data Changes                  │
│     │                              ├─ Verify Service Calls                 │
│     │                              │                                       │
│     ├─ Cleanup Test Environment ───┤                                       │
│     │                              │                                       │
│     │                              ├─ Stop Containers                      │
│     │                              │   ├─ Stop MongoDB                     │
│     │                              │   ├─ Stop Redis                       │
│     │                              │   └─ Stop WireMock                    │
│     │                              │                                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Architecture

The data flow through the testing infrastructure:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DATA FLOW ARCHITECTURE                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Test Setup Phase                                                           │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │   Test      │    │ Initialize  │    │   Create    │    │ Configure   │ │
│     │  Starts     │───▶│ Containers  │───▶│ Test Database│───▶│ WireMock    │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  Test Execution Phase                                                         │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │   Execute   │    │   Query     │    │   Process   │    │    Call     │ │
│     │   Service   │───▶│  MongoDB    │───▶│   Business  │───▶│   External  │ │
│     │   Method    │    │             │    │    Logic    │    │  Services   │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│                                │                    │    ┌─────────────┐    │
│                                │                    │    │ WireMock    │    │
│                                │                    └───▶│ Intercepts  │    │
│                                │                         └─────────────┘    │
│                                │                                │          │
│                                │                                ▼          │
│                                │                         ┌─────────────┐    │
│                                │                         │   Return    │    │
│                                │                         │ Mock Response│    │
│                                │                         └─────────────┘    │
│                                │                                │          │
│                                │                                ▼          │
│                                │                         ┌─────────────┐    │
│                                │                         │   Update    │    │
│                                │                         │ Redis Cache │    │
│                                │                         └─────────────┘    │
│                                                                             │
│  Test Validation Phase                                                      │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │  Validate   │    │   Verify    │    │    Check    │    │   Validate  │ │
│     │  Response   │───▶│  Database   │───▶│   External  │───▶│   Cache     │ │
│     │             │    │   State     │    │    Calls    │    │   State     │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│                                │                    │    ┌─────────────┐    │
│                                │                    └───▶│   Assert    │    │
│                                │                         │   Business  │    │
│                                │                         │    Rules    │    │
│                                │                         └─────────────┘    │
│                                                                             │
│  Test Cleanup Phase                                                          │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │  Cleanup    │    │    Stop     │    │   Release   │    │    Test     │ │
│     │  Test Data  │───▶│ Containers  │───▶│  Resources  │───▶│  Complete   │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Design Patterns

#### Base Test Class Pattern
```csharp
public abstract class BaseFunctionalTest : IAsyncLifetime
{
    protected IServiceProvider ServiceProvider { get; private set; }
    protected IContainer DatabaseContainer { get; private set; }
    protected IContainer CacheContainer { get; private set; }
    
    public virtual async Task InitializeAsync()
    {
        // Setup containers and services
    }
    
    public virtual async Task DisposeAsync()
    {
        // Cleanup resources
    }
}
```

### Infrastructure Architecture

The testing infrastructure is designed to be scalable, isolated, and performant:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        INFRASTRUCTURE ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. Test Runner Environment                                                 │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│     │   .NET      │    │   xUnit     │    │   Parallel  │                  │
│     │   Test      │    │  Framework  │    │ Execution   │                  │
│     │  Runner     │    │             │    │             │                  │
│     └─────────────┘    └─────────────┘    └─────────────┘                  │
│           │                    │                    │                      │
│           └────────────────────┼────────────────────┼──────────────────────┘
│                                │                    │                      │
│  2. Container Infrastructure                                               │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│     │   Docker    │    │ TestContainers│  │  Container  │                  │
│     │   Engine    │    │   Library   │    │Orchestrator │                  │
│     └─────────────┘    └─────────────┘    └─────────────┘                  │
│           │                    │                    │                      │
│           └────────────────────┼────────────────────┼──────────────────────┘
│                                │                    │                      │
│  3. Service Containers                                                     │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │   MongoDB   │    │    Redis    │    │  WireMock   │    │    Kafka    │ │
│     │    7.0      │    │  7-alpine   │    │   Server    │    │    3.4      │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  4. Test Infrastructure Services                                           │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │    Test     │    │    Test     │    │  WireMock   │    │  Container  │ │
│     │    Data     │    │    Data     │    │  Manager    │    │  Manager    │ │
│     │  Manager    │    │   Factory   │    │             │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  5. External Service Mocks                                                 │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │     DAS     │    │   UiPath    │    │    Spot     │    │    Kafka    │ │
│     │   Service   │    │   Mock      │    │   Manager   │    │    Mock      │ │
│     │    Mock     │    │             │    │    Mock     │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Deployment Architecture

The testing infrastructure can be deployed in different environments:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DEPLOYMENT ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. Local Development                                                       │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│     │   Local     │    │   Local     │    │   Local     │                  │
│     │   Docker    │    │   Tests     │    │ Containers  │                  │
│     └─────────────┘    └─────────────┘    └─────────────┘                  │
│           │                    │                    │                      │
│           └────────────────────┼────────────────────┼──────────────────────┘
│                                │                    │                      │
│  2. CI/CD Pipeline                                                          │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│     │   GitHub    │    │    Azure    │    │   Jenkins   │                  │
│     │   Actions   │    │   DevOps    │    │             │                  │
│     └─────────────┘    └─────────────┘    └─────────────┘                  │
│           │                    │                    │                      │
│           └────────────────────┼────────────────────┼──────────────────────┘
│                                │                    │                      │
│  3. Cloud Infrastructure                                                   │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│     │     AWS     │    │    Azure    │    │   Google    │                  │
│     │ ECS/Fargate │    │  Container  │    │   Cloud     │                  │
│     │             │    │  Instances  │    │    Run      │                  │
│     └─────────────┘    └─────────────┘    └─────────────┘                  │
│           │                    │                    │                      │
│           └────────────────────┼────────────────────┼──────────────────────┘
│                                │                    │                      │
│  4. Container Registry                                                      │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                  │
│     │   Docker    │    │    Azure    │    │     AWS     │                  │
│     │     Hub     │    │  Container  │    │     ECR     │                  │
│     │             │    │  Registry   │    │             │                  │
│     └─────────────┘    └─────────────┘    └─────────────┘                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Test Helper Pattern
```csharp
public static class TestHelpers
{
    public static TestData CreateTestData(TestScenario scenario)
    {
        // Factory method for test data creation
    }
    
    public static Mock<T> CreateMockService<T>() where T : class
    {
        // Consistent mock creation
    }
}
```

### Performance and Scaling Architecture

The testing infrastructure is designed to handle high-volume testing scenarios:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PERFORMANCE AND SCALING ARCHITECTURE                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. Test Execution Orchestration                                           │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │    Test     │    │    Test     │    │    Test     │    │    Test     │ │
│     │  Executor   │    │Parallelizer │    │   Queue     │    │  Results    │ │
│     │             │    │             │    │             │    │Aggregator   │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  2. Resource Pooling                                                         │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │  Container  │    │  Database   │    │    Redis    │    │    Mock     │ │
│     │    Pool     │    │    Pool     │    │    Pool     │    │   Service   │ │
│     │             │    │             │    │             │    │    Pool     │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  3. Load Distribution                                                         │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │    Load     │    │   Worker    │    │   Worker    │    │   Worker    │ │
│     │  Balancer   │    │   Node 1    │    │   Node 2    │    │   Node N    │ │
│     │             │    │             │    │             │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  4. Performance Monitoring                                                   │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │Performance  │    │  Metrics    │    │   Alert     │    │   Report    │ │
│     │  Monitor    │    │   Logger    │    │  Manager    │    │ Generator   │ │
│     │             │    │             │    │             │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Security and Isolation Architecture

The testing infrastructure ensures proper isolation and security:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECURITY AND ISOLATION ARCHITECTURE                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. Network Isolation                                                       │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │   Network   │    │   Firewall  │    │    VPN      │    │  Security   │ │
│     │  Isolation  │    │    Rules    │    │   Access    │    │   Groups    │ │
│     │   Layer     │    │             │    │             │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  2. Container Security                                                       │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │  Container  │    │    Image    │    │   Runtime   │    │Vulnerability│ │
│     │  Security   │    │  Scanning   │    │  Behavior   │    │   Checks    │ │
│     │             │    │             │    │             │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  3. Data Protection                                                           │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │     Data    │    │Encryption  │    │Encryption   │    │   Access    │ │
│     │ Protection  │    │  at Rest    │    │in Transit   │    │ Management  │ │
│     │             │    │             │    │             │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│           │                    │                    │                    │   │
│           └────────────────────┼────────────────────┼────────────────────┘   │
│                                │                    │                        │
│  4. Audit and Compliance                                                      │
│     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│     │    Audit    │    │ Compliance  │    │     Log     │    │   Real-time │ │
│     │ Controller  │    │  Checker    │    │Aggregator   │    │ Monitoring  │ │
│     │             │    │             │    │             │    │             │ │
│     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Test Scenario Pattern
```csharp
public enum TestScenario
{
    HappyPath,
    ErrorCondition,
    EdgeCase,
    BoundaryCondition
}

public class TestScenarioBuilder
{
    public TestScenarioBuilder WithScenario(TestScenario scenario)
    {
        // Build test scenario
        return this;
    }
}
```

---

## 🧪 Test Infrastructure

### Container Management

#### TestContainers Integration
```csharp
public class ContainerManager
{
    private readonly List<IContainer> _containers = new();
    
    public async Task<IContainer> StartMongoDbContainerAsync()
    {
        var container = new MongoDbBuilder()
            .WithImage("mongo:7.0")
            .WithPortBinding(27017, true)
            .Build();
            
        await container.StartAsync();
        _containers.Add(container);
        return container;
    }
    
    public async Task CleanupAsync()
    {
        foreach (var container in _containers)
        {
            await container.DisposeAsync();
        }
        _containers.Clear();
    }
}
```

#### Service Configuration
```csharp
public class TestServiceConfiguration
{
    public static IServiceCollection ConfigureTestServices(
        string mongoConnectionString,
        string redisConnectionString,
        string wireMockUrl)
    {
        var services = new ServiceCollection();
        
        // Configure MongoDB
        services.AddSingleton<IMongoClient>(sp => 
            new MongoClient(mongoConnectionString));
            
        // Configure Redis
        services.AddSingleton<IConnectionMultiplexer>(sp => 
            ConnectionMultiplexer.Connect(redisConnectionString));
            
        // Configure HTTP mocking
        services.AddHttpClient("DAS", client => 
            client.BaseAddress = new Uri(wireMockUrl));
            
        return services;
    }
}
```

### Dependency Injection Setup

#### Service Registration
```csharp
public class TestServiceProviderBuilder
{
    public static IServiceProvider BuildServiceProvider(
        IContainer mongoContainer,
        IContainer redisContainer,
        IContainer wireMockContainer)
    {
        var services = new ServiceCollection();
        
        // Core services
        services.AddLogging(builder => 
            builder.AddConsole().AddDebug());
            
        // Application services
        services.AddScoped<IPendingEcRepOrderFlow, PendingEcRepOrderFlowService>();
        services.AddScoped<IKafkaProducer, MockKafkaProducer>();
        
        // Infrastructure
        services.AddSingleton<INoSqlDal, NoSqlDal>();
        services.AddSingleton<IDASHelper, DASHelper>();
        
        return services.BuildServiceProvider();
    }
}
```

---

## 🔧 Service Testing Patterns

### Controller Testing Pattern

#### HTTP Request Testing
```csharp
[Fact]
public async Task GetNewWocOrders_WithValidRequest_Returns200WithOrders()
{
    // Arrange
    var controller = CreateController();
    var request = CreateValidRequest();
    
    // Act
    var result = await controller.GetNewWocOrders(request);
    
    // Assert
    var actionResult = Assert.IsType<OkObjectResult>(result);
    var response = Assert.IsType<GetNewWocOrdersResponse>(actionResult.Value);
    Assert.Equal(200, actionResult.StatusCode);
    Assert.NotEmpty(response.RepOrderNumbers);
}
```

**Explanation:**
This test demonstrates the **Arrange-Act-Assert (AAA)** pattern for controller testing:
- **Arrange**: Sets up the test environment, creates the controller instance, and prepares test data
- **Act**: Executes the actual method being tested
- **Assert**: Verifies the expected outcomes including HTTP status codes, response types, and data content

**Key Testing Principles:**
- **Isolation**: Each test creates its own controller instance
- **Realism**: Uses actual controller behavior without mocking the controller itself
- **Completeness**: Tests both the HTTP response structure and business logic results

#### Error Handling Testing
```csharp
[Fact]
public async Task GetNewWocOrders_WhenServiceThrowsException_Returns500InternalServerError()
{
    // Arrange
    var mockService = new Mock<IPendingEcRepOrderFlow>();
    mockService.Setup(s => s.GetNewWocOrders(It.IsAny<GetNewWocOrdersRequest>()))
        .ThrowsAsync(new InvalidOperationException("Service error"));
        
    var controller = CreateController(mockService.Object);
    
    // Act
    var result = await controller.GetNewWocOrders(CreateValidRequest());
    
    // Assert
    var actionResult = Assert.IsType<ObjectResult>(result);
    Assert.Equal(500, actionResult.StatusCode);
    Assert.Contains("Service error", actionResult.Value.ToString());
}
```

**Explanation:**
This test validates **error handling and exception propagation**:
- **Mocking Strategy**: Mocks the service layer to simulate failures
- **Exception Simulation**: Forces the service to throw specific exceptions
- **Error Response Validation**: Ensures proper HTTP status codes and error messages
- **Graceful Degradation**: Verifies the controller handles errors without crashing

**Advanced Error Testing Patterns:**
```csharp
[Theory]
[InlineData(typeof(ValidationException), 400, "Bad Request")]
[InlineData(typeof(UnauthorizedAccessException), 401, "Unauthorized")]
[InlineData(typeof(NotFoundException), 404, "Not Found")]
[InlineData(typeof(InvalidOperationException), 500, "Internal Server Error")]
public async Task GetNewWocOrders_WithDifferentExceptions_ReturnsCorrectStatusCodes(
    Type exceptionType, int expectedStatusCode, string expectedStatusText)
{
    // Arrange
    var mockService = new Mock<IPendingEcRepOrderFlow>();
    var exception = (Exception)Activator.CreateInstance(exceptionType, "Test error");
    mockService.Setup(s => s.GetNewWocOrders(It.IsAny<GetNewWocOrdersRequest>()))
        .ThrowsAsync(exception);
        
    var controller = CreateController(mockService.Object);
    
    // Act
    var result = await controller.GetNewWocOrders(CreateValidRequest());
    
    // Assert
    var actionResult = Assert.IsType<ObjectResult>(result);
    Assert.Equal(expectedStatusCode, actionResult.StatusCode);
}
```

**Comprehensive Controller Test Suite Example:**
```csharp
[Collection("ControllerTests")]
public class PendingEcRepOrderControllerTests : BaseFunctionalTest
{
    private readonly PendingEcRepOrderController _controller;
    private readonly Mock<IPendingEcRepOrderFlow> _mockService;
    
    public PendingEcRepOrderControllerTests()
    {
        _mockService = new Mock<IPendingEcRepOrderFlow>();
        _controller = CreateController(_mockService.Object);
    }
    
    [Fact]
    public async Task GetNewWocOrders_WithNullRequest_Returns400BadRequest()
    {
        // Act
        var result = await _controller.GetNewWocOrders(null);
        
        // Assert
        var badRequestResult = Assert.IsType<BadRequestObjectResult>(result);
        Assert.Equal(400, badRequestResult.StatusCode);
    }
    
    [Fact]
    public async Task GetNewWocOrders_WithInvalidStationId_Returns400BadRequest()
    {
        // Arrange
        var request = new GetNewWocOrdersRequest { StationId = 0 };
        
        // Act
        var result = await _controller.GetNewWocOrders(request);
        
        // Assert
        var badRequestResult = Assert.IsType<BadRequestObjectResult>(result);
        Assert.Equal(400, badRequestResult.StatusCode);
    }
    
    [Fact]
    public async Task GetNewWocOrders_WithValidRequest_LogsInformation()
    {
        // Arrange
        var request = CreateValidRequest();
        var logger = GetLogger<PendingEcRepOrderController>();
        
        // Act
        await _controller.GetNewWocOrders(request);
        
        // Assert
        logger.Verify(
            x => x.Log(
                LogLevel.Information,
                It.IsAny<EventId>(),
                It.Is<It.IsAnyType>((v, t) => v.ToString().Contains("GetNewWocOrders")),
                It.IsAny<Exception>(),
                It.IsAny<Func<It.IsAnyType, Exception, string>>()),
            Times.Once);
    }
}
```

### Service Testing Pattern

#### Business Logic Testing
```csharp
[Fact]
public async Task GetOrdersToBeDownloadedByUiPath_WithValidStation_ShouldReturnSuccessResponse()
{
    // Arrange
    var service = CreateService();
    var testData = TestHelpers.CreateTestData(TestScenario.RegularOrders);
    await SetupTestDataAsync(testData);
    
    // Act
    var result = await service.GetOrdersToBeDownloadedByUiPath(TestStationName);
    
    // Assert
    Assert.NotNull(result);
    Assert.Equal(200, result.StatusCode);
    Assert.Equal("SUCCESS", result.Data.Status);
    Assert.NotEmpty(result.Data.OrderIds);
}
```

**Explanation:**
This test validates the **core business logic** of the service:
- **Data Setup**: Creates realistic test data using factory patterns
- **Service Isolation**: Tests the service in isolation from external dependencies
- **Business Rule Validation**: Ensures the service follows business rules and returns expected data structures
- **Response Format**: Verifies the service returns properly formatted responses

**Advanced Business Logic Testing Patterns:**
```csharp
[Theory]
[InlineData("STATION_A", OrderStatus.Pending, 5)]
[InlineData("STATION_B", OrderStatus.Ready, 3)]
[InlineData("STATION_C", OrderStatus.Processing, 0)]
public async Task GetOrdersToBeDownloadedByUiPath_WithDifferentStations_ReturnsCorrectOrderCounts(
    string stationName, OrderStatus expectedStatus, int expectedCount)
{
    // Arrange
    var service = CreateService();
    var testData = TestHelpers.CreateTestData(TestScenario.CustomOrders, new
    {
        StationName = stationName,
        OrderStatus = expectedStatus,
        OrderCount = expectedCount
    });
    await SetupTestDataAsync(testData);
    
    // Act
    var result = await service.GetOrdersToBeDownloadedByUiPath(stationName);
    
    // Assert
    Assert.NotNull(result);
    Assert.Equal(200, result.StatusCode);
    Assert.Equal(expectedCount, result.Data.OrderIds.Count);
    
    // Verify business rules
    foreach (var orderId in result.Data.OrderIds)
    {
        var order = await GetOrderFromDatabaseAsync(orderId);
        Assert.Equal(expectedStatus, order.Status);
        Assert.Equal(stationName, order.StationName);
    }
}
```

#### Integration Testing
```csharp
[Fact]
public async Task GetOrdersToBeDownloadedByUiPath_WithDASIntegration_ShouldHandleServiceResponses()
{
    // Arrange
    var wireMockServer = WireMockServer.Start();
    var dasHelper = CreateDASHelper(wireMockServer.Urls.First());
    
    // Setup WireMock stubs
    wireMockServer.Given(Request.Create().WithPath("/odata"))
        .RespondWith(Response.Create().WithBody(GetODataMetadata()));
        
    var service = CreateService(dasHelper);
    
    // Act
    var result = await service.GetOrdersToBeDownloadedByUiPath(TestStationName);
    
    // Assert
    Assert.NotNull(result);
    wireMockServer.Verify(Request.Create().WithPath("/odata"), 1);
}
```

**Explanation:**
This test validates **external service integration**:
- **HTTP Mocking**: Uses WireMock to simulate external HTTP services
- **Service Communication**: Tests how the service communicates with external dependencies
- **Response Handling**: Verifies proper handling of external service responses
- **Verification**: Ensures the service makes expected calls to external services

**Comprehensive Service Test Suite Example:**
```csharp
[Collection("ServiceTests")]
public class PendingEcRepOrderFlowServiceTests : BaseFunctionalTest
{
    private readonly IPendingEcRepOrderFlow _service;
    private readonly Mock<INoSqlDal> _mockNoSqlDal;
    private readonly Mock<IDASHelper> _mockDasHelper;
    private readonly Mock<IKafkaProducer> _mockKafkaProducer;
    
    public PendingEcRepOrderFlowServiceTests()
    {
        _mockNoSqlDal = new Mock<INoSqlDal>();
        _mockDasHelper = new Mock<IDASHelper>();
        _mockKafkaProducer = new Mock<IKafkaProducer>();
        
        _service = new PendingEcRepOrderFlowService(
            _mockNoSqlDal.Object,
            _mockDasHelper.Object,
            _mockKafkaProducer.Object,
            GetLogger<PendingEcRepOrderFlowService>());
    }
    
    [Fact]
    public async Task GetNewWocOrders_WithValidStation_ShouldReturnOrders()
    {
        // Arrange
        var stationId = 12345UL;
        var request = new GetNewWocOrdersRequest { StationId = stationId };
        
        var mockOrders = new List<OrderList>
        {
            new() { Id = 1, StationId = stationId, OrderNumber = "WOC-001", DownloadingStatus = "PENDING" },
            new() { Id = 2, StationId = stationId, OrderNumber = "WOC-002", DownloadingStatus = "PENDING" }
        };
        
        _mockNoSqlDal.Setup(x => x.GetOrdersByStationAsync(stationId))
            .ReturnsAsync(mockOrders);
            
        // Act
        var result = await _service.GetNewWocOrders(request);
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal(2, result.RepOrderNumbers.Length);
        Assert.Contains("WOC-001", result.RepOrderNumbers);
        Assert.Contains("WOC-002", result.RepOrderNumbers);
        
        // Verify service interactions
        _mockNoSqlDal.Verify(x => x.GetOrdersByStationAsync(stationId), Times.Once);
    }
    
    [Fact]
    public async Task GetNewWocOrders_WithNoOrders_ShouldReturnEmptyResponse()
    {
        // Arrange
        var stationId = 12345UL;
        var request = new GetNewWocOrdersRequest { StationId = stationId };
        
        _mockNoSqlDal.Setup(x => x.GetOrdersByStationAsync(stationId))
            .ReturnsAsync(new List<OrderList>());
            
        // Act
        var result = await _service.GetNewWocOrders(request);
        
        // Assert
        Assert.NotNull(result);
        Assert.Empty(result.RepOrderNumbers);
        Assert.False(result.IsWork);
    }
    
    [Fact]
    public async Task GetNewWocOrders_WhenDatabaseThrowsException_ShouldPropagateError()
    {
        // Arrange
        var stationId = 12345UL;
        var request = new GetNewWocOrdersRequest { StationId = stationId };
        
        _mockNoSqlDal.Setup(x => x.GetOrdersByStationAsync(stationId))
            .ThrowsAsync(new MongoException("Database connection failed"));
            
        // Act & Assert
        var exception = await Assert.ThrowsAsync<MongoException>(
            () => _service.GetNewWocOrders(request));
            
        Assert.Contains("Database connection failed", exception.Message);
    }
    
    [Fact]
    public async Task GetNewWocOrders_WithComplexBusinessRules_ShouldApplyFiltersCorrectly()
    {
        // Arrange
        var stationId = 12345UL;
        var request = new GetNewWocOrdersRequest { StationId = stationId };
        
        var mockOrders = new List<OrderList>
        {
            new() { Id = 1, StationId = stationId, OrderNumber = "WOC-001", DownloadingStatus = "PENDING", OrderPlus = "Master" },
            new() { Id = 2, StationId = stationId, OrderNumber = "WOC-002", DownloadingStatus = "COMPLETED", OrderPlus = "Regular" },
            new() { Id = 3, StationId = stationId, OrderNumber = "WOC-003", DownloadingStatus = "PENDING", OrderPlus = "Regular" },
            new() { Id = 4, StationId = stationId, OrderNumber = "WOC-004", DownloadingStatus = "FAILED", OrderPlus = "Master" }
        };
        
        _mockNoSqlDal.Setup(x => x.GetOrdersByStationAsync(stationId))
            .ReturnsAsync(mockOrders);
            
        // Act
        var result = await _service.GetNewWocOrders(request);
        
        // Assert
        Assert.NotNull(result);
        // Should only return PENDING orders
        Assert.Equal(2, result.RepOrderNumbers.Length);
        Assert.Contains("WOC-001", result.RepOrderNumbers);
        Assert.Contains("WOC-003", result.RepOrderNumbers);
        Assert.DoesNotContain("WOC-002", result.RepOrderNumbers); // COMPLETED
        Assert.DoesNotContain("WOC-004", result.RepOrderNumbers); // FAILED
    }
    
    [Fact]
    public async Task GetNewWocOrders_WithKafkaIntegration_ShouldPublishMessages()
    {
        // Arrange
        var stationId = 12345UL;
        var request = new GetNewWocOrdersRequest { StationId = stationId };
        
        var mockOrders = new List<OrderList>
        {
            new() { Id = 1, StationId = stationId, OrderNumber = "WOC-001", DownloadingStatus = "PENDING" }
        };
        
        _mockNoSqlDal.Setup(x => x.GetOrdersByStationAsync(stationId))
            .ReturnsAsync(mockOrders);
            
        _mockKafkaProducer.Setup(x => x.ProduceAsync(It.IsAny<KafkaMessage>()))
            .Returns(Task.CompletedTask);
            
        // Act
        var result = await _service.GetNewWocOrders(request);
        
        // Assert
        Assert.NotNull(result);
        
        // Verify Kafka message was published
        _mockKafkaProducer.Verify(x => x.ProduceAsync(It.Is<KafkaMessage>(msg => 
            msg.Topic == "order-status-updates" && 
            msg.Payload.ToString().Contains("WOC-001"))), Times.Once);
    }
}
```

**Service Testing Best Practices:**
1. **Mock External Dependencies**: Use mocks for databases, HTTP clients, and message queues
2. **Test Business Rules**: Focus on validating business logic and rules
3. **Verify Service Interactions**: Ensure services communicate correctly with dependencies
4. **Test Edge Cases**: Cover scenarios like empty data, exceptions, and boundary conditions
5. **Use Realistic Data**: Create test data that represents real-world scenarios
6. **Test Error Handling**: Verify proper error propagation and handling
7. **Performance Testing**: Include tests for performance-critical operations

---

## 📊 Data Management

### Test Data Strategy

#### Data Isolation
```csharp
public class TestDataManager
{
    private readonly IMongoClient _mongoClient;
    private readonly List<string> _createdCollections = new();
    
    public async Task<string> CreateTestDatabaseAsync()
    {
        var databaseName = $"test_db_{Guid.NewGuid():N}";
        var database = _mongoClient.GetDatabase(databaseName);
        
        // Create test collections
        await CreateTestCollectionsAsync(database);
        
        return databaseName;
    }
    
    public async Task CleanupAsync()
    {
        foreach (var collectionName in _createdCollections)
        {
            await _mongoClient.DropDatabaseAsync(collectionName);
        }
    }
}
```

**Explanation:**
This pattern ensures **complete data isolation** between tests:
- **Unique Database Names**: Each test gets its own database using GUIDs
- **Collection Tracking**: Maintains a list of created collections for cleanup
- **Automatic Cleanup**: Ensures no test data persists between test runs
- **Parallel Safety**: Multiple tests can run simultaneously without data conflicts

**Advanced Data Isolation Patterns:**
```csharp
public class AdvancedTestDataManager : IAsyncDisposable
{
    private readonly IMongoClient _mongoClient;
    private readonly List<string> _createdDatabases = new();
    private readonly List<string> _createdCollections = new();
    private readonly SemaphoreSlim _semaphore = new SemaphoreSlim(1, 1);
    
    public async Task<string> CreateTestDatabaseAsync(string testName = null)
    {
        await _semaphore.WaitAsync();
        try
        {
            var timestamp = DateTime.UtcNow.ToString("yyyyMMdd_HHmmss");
            var testIdentifier = testName ?? TestContext.CurrentContext.Test.Name;
            var databaseName = $"test_{testIdentifier}_{timestamp}_{Guid.NewGuid():N}";
            
            var database = _mongoClient.GetDatabase(databaseName);
            await CreateTestCollectionsAsync(database);
            
            _createdDatabases.Add(databaseName);
            return databaseName;
        }
        finally
        {
            _semaphore.Release();
        }
    }
    
    public async Task<string> CreateTestCollectionAsync(string databaseName, string collectionName)
    {
        var database = _mongoClient.GetDatabase(databaseName);
        var collection = database.GetCollection<BsonDocument>(collectionName);
        
        // Create indexes for performance
        await CreateIndexesAsync(collection);
        
        _createdCollections.Add($"{databaseName}.{collectionName}");
        return collectionName;
    }
    
    private async Task CreateIndexesAsync(IMongoCollection<BsonDocument> collection)
    {
        var indexModels = new[]
        {
            new CreateIndexModel<BsonDocument>(Builders<BsonDocument>.IndexKeys.Ascending("StationId")),
            new CreateIndexModel<BsonDocument>(Builders<BsonDocument>.IndexKeys.Ascending("OrderNumber")),
            new CreateIndexModel<BsonDocument>(Builders<BsonDocument>.IndexKeys.Ascending("DownloadingStatus"))
        };
        
        await collection.Indexes.CreateManyAsync(indexModels);
    }
    
    public async ValueTask DisposeAsync()
    {
        foreach (var databaseName in _createdDatabases)
        {
            try
            {
                await _mongoClient.DropDatabaseAsync(databaseName);
            }
            catch (Exception ex)
            {
                // Log cleanup errors but don't fail disposal
                Console.WriteLine($"Failed to cleanup database {databaseName}: {ex.Message}");
            }
        }
        
        _createdDatabases.Clear();
        _createdCollections.Clear();
    }
}
```

**Data Isolation Best Practices:**
1. **Unique Identifiers**: Use timestamps and GUIDs to ensure uniqueness
2. **Hierarchical Cleanup**: Clean up collections before databases
3. **Error Handling**: Handle cleanup failures gracefully
4. **Thread Safety**: Use semaphores for concurrent access
5. **Performance**: Create indexes for realistic performance characteristics

#### Test Data Factories
```csharp
public static class TestDataFactory
{
    public static OrderList CreateOrderList(
        string orderNumber = "TEST001",
        string status = "PENDING",
        bool isMaster = false)
    {
        return new OrderList
        {
            Id = Random.Shared.Next(1, 10000),
            StationId = TestStationId,
            OrderNumber = orderNumber,
            DownloadingStatus = status,
            OrderPlus = isMaster ? "Master" : "Regular"
        };
    }
    
    public static RevisionWindowManager CreateRevisionWindow(
        string state = "initiated",
        List<RevisionEventMetadata> events = null)
    {
        return new RevisionWindowManager
        {
            Id = Random.Shared.Next(1, 10000),
            StationId = TestStationId,
            RevisionState = state,
            RevisionEvents = events ?? CreateDefaultEvents()
        };
    }
}
```

**Explanation:**
Test data factories provide **consistent, realistic test data**:
- **Default Values**: Sensible defaults for common test scenarios
- **Parameterization**: Flexible creation with custom parameters
- **Realistic Data**: Data that represents actual business scenarios
- **Reusability**: Consistent data across multiple tests

**Advanced Test Data Factory Patterns:**
```csharp
public static class AdvancedTestDataFactory
{
    private static readonly Random _random = new Random();
    
    // Fluent Builder Pattern for Complex Objects
    public class OrderListBuilder
    {
        private OrderList _order = new();
        
        public OrderListBuilder WithId(int id)
        {
            _order.Id = id;
            return this;
        }
        
        public OrderListBuilder WithStationId(ulong stationId)
        {
            _order.StationId = stationId;
            return this;
        }
        
        public OrderListBuilder WithOrderNumber(string orderNumber)
        {
            _order.OrderNumber = orderNumber;
            return this;
        }
        
        public OrderListBuilder WithStatus(string status)
        {
            _order.DownloadingStatus = status;
            return this;
        }
        
        public OrderListBuilder AsMasterOrder()
        {
            _order.OrderPlus = "Master";
            return this;
        }
        
        public OrderListBuilder AsRegularOrder()
        {
            _order.OrderPlus = "Regular";
            return this;
        }
        
        public OrderListBuilder WithRandomData()
        {
            _order.Id = _random.Next(1, 10000);
            _order.StationId = (ulong)_random.Next(1000, 9999);
            _order.OrderNumber = $"WOC-{_random.Next(100000, 999999):D6}";
            _order.DownloadingStatus = GetRandomStatus();
            _order.OrderPlus = _random.Next(2) == 0 ? "Master" : "Regular";
            return this;
        }
        
        public OrderList Build() => _order;
        
        private string GetRandomStatus() => _random.Next(4) switch
        {
            0 => "PENDING",
            1 => "PROCESSING",
            2 => "COMPLETED",
            3 => "FAILED",
            _ => "PENDING"
        };
    }
    
    // Factory Methods for Common Scenarios
    public static OrderList CreatePendingOrder(ulong stationId = TestStationId)
    {
        return new OrderListBuilder()
            .WithRandomData()
            .WithStationId(stationId)
            .WithStatus("PENDING")
            .Build();
    }
    
    public static OrderList CreateMasterOrder(ulong stationId = TestStationId)
    {
        return new OrderListBuilder()
            .WithRandomData()
            .WithStationId(stationId)
            .AsMasterOrder()
            .Build();
    }
    
    public static OrderList CreateCompletedOrder(ulong stationId = TestStationId)
    {
        return new OrderListBuilder()
            .WithRandomData()
            .WithStationId(stationId)
            .WithStatus("COMPLETED")
            .Build();
    }
    
    // Bulk Data Creation
    public static List<OrderList> CreateOrderList(int count, ulong stationId = TestStationId)
    {
        var orders = new List<OrderList>();
        for (int i = 0; i < count; i++)
        {
            orders.Add(new OrderListBuilder()
                .WithRandomData()
                .WithStationId(stationId)
                .Build());
        }
        return orders;
    }
    
    public static List<OrderList> CreateOrderListWithStatuses(
        Dictionary<string, int> statusCounts, 
        ulong stationId = TestStationId)
    {
        var orders = new List<OrderList>();
        foreach (var kvp in statusCounts)
        {
            for (int i = 0; i < kvp.Value; i++)
            {
                orders.Add(new OrderListBuilder()
                    .WithRandomData()
                    .WithStationId(stationId)
                    .WithStatus(kvp.Key)
                    .Build());
            }
        }
        return orders;
    }
    
    // Complex Business Scenarios
    public static TestScenario CreateBusinessScenario(string scenarioName)
    {
        return scenarioName.ToLower() switch
        {
            "high-volume-station" => new TestScenario
            {
                Orders = CreateOrderList(100, TestStationId),
                RevisionWindows = CreateRevisionWindows(5, TestStationId),
                ExpectedOrderCount = 100,
                ExpectedProcessingTime = TimeSpan.FromMinutes(10)
            },
            "mixed-order-types" => new TestScenario
            {
                Orders = CreateOrderListWithStatuses(new Dictionary<string, int>
                {
                    ["PENDING"] = 20,
                    ["PROCESSING"] = 15,
                    ["COMPLETED"] = 30,
                    ["FAILED"] = 5
                }, TestStationId),
                RevisionWindows = CreateRevisionWindows(3, TestStationId),
                ExpectedOrderCount = 70,
                ExpectedProcessingTime = TimeSpan.FromMinutes(5)
            },
            "error-scenario" => new TestScenario
            {
                Orders = CreateOrderListWithStatuses(new Dictionary<string, int>
                {
                    ["PENDING"] = 5,
                    ["FAILED"] = 15
                }, TestStationId),
                RevisionWindows = CreateRevisionWindows(1, TestStationId),
                ExpectedOrderCount = 5,
                ExpectedProcessingTime = TimeSpan.FromMinutes(2),
                ShouldThrowException = true
            },
            _ => throw new ArgumentException($"Unknown scenario: {scenarioName}")
        };
    }
    
    // Helper Methods
    private static List<RevisionWindowManager> CreateRevisionWindows(int count, ulong stationId)
    {
        var windows = new List<RevisionWindowManager>();
        for (int i = 0; i < count; i++)
        {
            windows.Add(new RevisionWindowManager
            {
                Id = _random.Next(1, 10000),
                StationId = stationId,
                RevisionState = "initiated",
                RevisionEvents = CreateDefaultEvents()
            });
        }
        return windows;
    }
    
    private static List<RevisionEventMetadata> CreateDefaultEvents()
    {
        return new List<RevisionEventMetadata>
        {
            new() { EventType = "OrderCreated", Timestamp = DateTime.UtcNow.AddMinutes(-5) },
            new() { EventType = "OrderAssigned", Timestamp = DateTime.UtcNow.AddMinutes(-3) }
        };
    }
}

// Supporting Classes
public class TestScenario
{
    public List<OrderList> Orders { get; set; } = new();
    public List<RevisionWindowManager> RevisionWindows { get; set; } = new();
    public int ExpectedOrderCount { get; set; }
    public TimeSpan ExpectedProcessingTime { get; set; }
    public bool ShouldThrowException { get; set; }
}
```

**Test Data Factory Best Practices:**
1. **Fluent Builders**: Use builder pattern for complex object creation
2. **Scenario-Based Creation**: Create data for specific business scenarios
3. **Randomization**: Use random data to catch edge cases
4. **Bulk Creation**: Support creating multiple objects efficiently
5. **Business Logic**: Reflect actual business rules and constraints
6. **Flexibility**: Allow customization while providing sensible defaults
7. **Performance**: Optimize for test execution speed

### Data Cleanup

#### Automatic Cleanup
```csharp
public class TestCleanupManager : IAsyncDisposable
{
    private readonly List<Func<Task>> _cleanupActions = new();
    
    public void AddCleanupAction(Func<Task> cleanupAction)
    {
        _cleanupActions.Add(cleanupAction);
    }
    
    public async ValueTask DisposeAsync()
    {
        foreach (var cleanupAction in _cleanupActions)
        {
            try
            {
                await cleanupAction();
            }
            catch (Exception ex)
            {
                // Log cleanup errors but don't fail tests
                Console.WriteLine($"Cleanup error: {ex.Message}");
            }
        }
    }
}
```

---

## 🎭 Mocking Strategy

### HTTP Service Mocking

#### WireMock Configuration
```csharp
public class WireMockManager
{
    private WireMockServer _server;
    
    public async Task<WireMockServer> StartServerAsync()
    {
        _server = WireMockServer.Start();
        
        // Configure default stubs
        ConfigureDefaultStubs();
        
        return _server;
    }
    
    private void ConfigureDefaultStubs()
    {
        // OData metadata stub
        _server.Given(Request.Create()
            .WithPath("/odata")
            .UsingGet())
            .RespondWith(Response.Create()
                .WithBody(GetODataMetadata())
                .WithHeader("Content-Type", "application/xml"));
                
        // Default error responses
        _server.Given(Request.Create()
            .AtPriority(1000))
            .RespondWith(Response.Create()
                .WithStatusCode(404)
                .WithBody("Not Found"));
    }
}
```

#### Service Mocking
```csharp
public class MockServiceBuilder
{
    public static Mock<IPendingEcRepOrderFlow> CreatePendingEcRepOrderFlowMock()
    {
        var mock = new Mock<IPendingEcRepOrderFlow>();
        
        // Default successful response
        mock.Setup(s => s.GetNewWocOrders(It.IsAny<GetNewWocOrdersRequest>()))
            .ReturnsAsync(new GetNewWocOrdersResponse
            {
                StationName = TestStationName,
                RepOrderNumbers = new[] { "WOC-000001", "WOC-000002" },
                IsWork = false
            });
            
        return mock;
    }
}
```

### Database Mocking

#### In-Memory Database
```csharp
public class InMemoryDatabaseManager
{
    private readonly Dictionary<string, List<object>> _collections = new();
    
    public void InsertData<T>(string collectionName, T data)
    {
        if (!_collections.ContainsKey(collectionName))
        {
            _collections[collectionName] = new List<object>();
        }
        
        _collections[collectionName].Add(data);
    }
    
    public List<T> GetData<T>(string collectionName)
    {
        if (!_collections.ContainsKey(collectionName))
        {
            return new List<T>();
        }
        
        return _collections[collectionName].Cast<T>().ToList();
    }
}
```

---

## 🐳 Container Management

### Container Lifecycle

#### Startup Sequence
```csharp
public class ContainerOrchestrator
{
    public async Task<TestEnvironment> StartTestEnvironmentAsync()
    {
        var environment = new TestEnvironment();
        
        try
        {
            // Start MongoDB
            environment.MongoContainer = await StartMongoDbContainerAsync();
            
            // Start Redis
            environment.RedisContainer = await StartRedisContainerAsync();
            
            // Start WireMock
            environment.WireMockContainer = await StartWireMockContainerAsync();
            
            // Wait for services to be ready
            await WaitForServicesReadyAsync(environment);
            
            return environment;
        }
        catch
        {
            await environment.DisposeAsync();
            throw;
        }
    }
    
    private async Task WaitForServicesReadyAsync(TestEnvironment environment)
    {
        // Wait for MongoDB
        await WaitForMongoDbReadyAsync(environment.MongoContainer);
        
        // Wait for Redis
        await WaitForRedisReadyAsync(environment.RedisContainer);
        
        // Wait for WireMock
        await WaitForWireMockReadyAsync(environment.WireMockContainer);
    }
}
```

#### Health Checks
```csharp
public class ContainerHealthChecker
{
    public async Task<bool> IsMongoDbHealthyAsync(IContainer container)
    {
        try
        {
            var connectionString = GetMongoConnectionString(container);
            var client = new MongoClient(connectionString);
            
            // Test connection
            await client.GetDatabase("admin").RunCommandAsync<BsonDocument>("{ping: 1}");
            return true;
        }
        catch
        {
            return false;
        }
    }
    
    public async Task<bool> IsRedisHealthyAsync(IContainer container)
    {
        try
        {
            var connectionString = GetRedisConnectionString(container);
            var redis = ConnectionMultiplexer.Connect(connectionString);
            
            // Test connection
            var db = redis.GetDatabase();
            await db.PingAsync();
            return true;
        }
        catch
        {
            return false;
        }
    }
}
```

### Resource Optimization

#### Container Reuse
```csharp
public class ContainerPool
{
    private readonly ConcurrentQueue<IContainer> _availableContainers = new();
    private readonly SemaphoreSlim _semaphore = new SemaphoreSlim(5); // Max 5 concurrent containers
    
    public async Task<IContainer> GetContainerAsync()
    {
        await _semaphore.WaitAsync();
        
        if (_availableContainers.TryDequeue(out var container))
        {
            return container;
        }
        
        return await CreateNewContainerAsync();
    }
    
    public void ReturnContainer(IContainer container)
    {
        if (container.State == ContainerState.Running)
        {
            _availableContainers.Enqueue(container);
        }
        else
        {
            container.DisposeAsync();
        }
        
        _semaphore.Release();
    }
}
```

---

## ⚡ Performance & Optimization

### Test Execution Optimization

#### Parallel Execution
```csharp
[Collection("FunctionalTests")]
public class ParallelTestSuite
{
    [Fact]
    public async Task Test1() { /* Test implementation */ }
    
    [Fact]
    public async Task Test2() { /* Test implementation */ }
    
    [Fact]
    public async Task Test3() { /* Test implementation */ }
}

[CollectionDefinition("FunctionalTests")]
public class FunctionalTestsCollection : ICollectionFixture<TestEnvironmentFixture>
{
    // Collection-level setup and teardown
}
```

#### Resource Pooling
```csharp
public class ResourcePool<T> where T : class, IDisposable
{
    private readonly ConcurrentQueue<T> _pool = new();
    private readonly Func<T> _factory;
    private readonly int _maxSize;
    
    public ResourcePool(Func<T> factory, int maxSize = 10)
    {
        _factory = factory;
        _maxSize = maxSize;
    }
    
    public T Get()
    {
        if (_pool.TryDequeue(out var resource))
        {
            return resource;
        }
        
        return _factory();
    }
    
    public void Return(T resource)
    {
        if (_pool.Count < _maxSize)
        {
            _pool.Enqueue(resource);
        }
        else
        {
            resource.Dispose();
        }
    }
}
```

### Memory Management

#### Disposable Pattern
```csharp
public class TestResourceManager : IAsyncDisposable
{
    private readonly List<IAsyncDisposable> _resources = new();
    
    public void TrackResource(IAsyncDisposable resource)
    {
        _resources.Add(resource);
    }
    
    public async ValueTask DisposeAsync()
    {
        foreach (var resource in _resources)
        {
            await resource.DisposeAsync();
        }
        _resources.Clear();
    }
}
```

---

## 🔒 Security & Best Practices

### Test Data Security

#### Sensitive Data Handling
```csharp
public class TestDataSecurity
{
    public static string SanitizeConnectionString(string connectionString)
    {
        // Remove sensitive information from connection strings
        var uri = new Uri(connectionString);
        var builder = new UriBuilder(uri)
        {
            UserName = "test_user",
            Password = "test_password"
        };
        
        return builder.Uri.ToString();
    }
    
    public static T CreateAnonymousData<T>()
    {
        // Create test data without sensitive information
        return Activator.CreateInstance<T>();
    }
}
```

#### Environment Isolation
```csharp
public class EnvironmentIsolation
{
    public static void EnsureTestEnvironment()
    {
        // Verify we're not running against production
        var environment = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT");
        if (string.IsNullOrEmpty(environment) || environment.Equals("Production", StringComparison.OrdinalIgnoreCase))
        {
            throw new InvalidOperationException("Tests cannot run against production environment");
        }
    }
    
    public static void UseTestConfiguration()
    {
        // Override configuration for test environment
        Environment.SetEnvironmentVariable("MONGODB_CONNECTION_STRING", "mongodb://localhost:27017/test");
        Environment.SetEnvironmentVariable("REDIS_CONNECTION_STRING", "localhost:6379");
    }
}
```

### Test Execution Security

#### Permission Checks
```csharp
public class TestPermissionChecker
{
    public static void EnsureTestPermissions()
    {
        // Check if tests have necessary permissions
        if (!HasDockerPermissions())
        {
            throw new UnauthorizedAccessException("Tests require Docker permissions");
        }
        
        if (!HasNetworkPermissions())
        {
            throw new UnauthorizedAccessException("Tests require network permissions");
        }
    }
    
    private static bool HasDockerPermissions()
    {
        try
        {
            var process = Process.Start(new ProcessStartInfo
            {
                FileName = "docker",
                Arguments = "info",
                RedirectStandardOutput = true,
                UseShellExecute = false
            });
            
            process.WaitForExit();
            return process.ExitCode == 0;
        }
        catch
        {
            return false;
        }
    }
}
```

---

## 🔗 Integration Points

### External Service Integration

#### DAS Service Integration
```csharp
public class DASServiceIntegration
{
    private readonly HttpClient _httpClient;
    private readonly string _baseUrl;
    
    public async Task<RevisionWindowManager> GetRevisionWindowAsync(ulong stationId)
    {
        var response = await _httpClient.GetAsync($"{_baseUrl}/odata/RevisionWindowManager?$filter=StationId eq {stationId}");
        
        if (!response.IsSuccessStatusCode)
        {
            throw new HttpRequestException($"DAS service error: {response.StatusCode}");
        }
        
        var content = await response.Content.ReadAsStringAsync();
        return JsonSerializer.Deserialize<RevisionWindowManager>(content);
    }
}
```

#### Kafka Integration
```csharp
public class KafkaIntegration
{
    private readonly IKafkaProducer _producer;
    
    public async Task PublishMessageAsync<T>(string topic, T message)
    {
        var kafkaMessage = new KafkaMessage<T>
        {
            Topic = topic,
            Payload = message,
            Timestamp = DateTime.UtcNow
        };
        
        await _producer.ProduceAsync(kafkaMessage);
    }
}
```

### Database Integration

#### MongoDB Integration
```csharp
public class MongoDbIntegration
{
    private readonly IMongoClient _client;
    private readonly string _databaseName;
    
    public async Task<T> GetDocumentAsync<T>(string collectionName, FilterDefinition<T> filter)
    {
        var database = _client.GetDatabase(_databaseName);
        var collection = database.GetCollection<T>(collectionName);
        
        return await collection.Find(filter).FirstOrDefaultAsync();
    }
    
    public async Task InsertDocumentAsync<T>(string collectionName, T document)
    {
        var database = _client.GetDatabase(_databaseName);
        var collection = database.GetCollection<T>(collectionName);
        
        await collection.InsertOneAsync(document);
    }
}
```

#### Redis Integration
```csharp
public class RedisIntegration
{
    private readonly IConnectionMultiplexer _redis;
    
    public async Task<T> GetValueAsync<T>(string key)
    {
        var database = _redis.GetDatabase();
        var value = await database.StringGetAsync(key);
        
        if (value.IsNull)
        {
            return default(T);
        }
        
        return JsonSerializer.Deserialize<T>(value);
    }
    
    public async Task SetValueAsync<T>(string key, T value, TimeSpan? expiry = null)
    {
        var database = _redis.GetDatabase();
        var serializedValue = JsonSerializer.Serialize(value);
        
        await database.StringSetAsync(key, serializedValue, expiry);
    }
}
```

---

## 📊 Monitoring & Observability

### Test Execution Monitoring

#### Performance Metrics
```csharp
public class TestPerformanceMonitor
{
    private readonly Stopwatch _stopwatch = new();
    private readonly List<TestMetric> _metrics = new();
    
    public void StartTest(string testName)
    {
        _stopwatch.Restart();
        _metrics.Add(new TestMetric { TestName = testName, StartTime = DateTime.UtcNow });
    }
    
    public void EndTest(string testName, bool passed)
    {
        _stopwatch.Stop();
        
        var metric = _metrics.FirstOrDefault(m => m.TestName == testName);
        if (metric != null)
        {
            metric.Duration = _stopwatch.Elapsed;
            metric.Passed = passed;
        }
    }
    
    public TestExecutionReport GenerateReport()
    {
        return new TestExecutionReport
        {
            TotalTests = _metrics.Count,
            PassedTests = _metrics.Count(m => m.Passed),
            FailedTests = _metrics.Count(m => !m.Passed),
            AverageDuration = TimeSpan.FromTicks((long)_metrics.Average(m => m.Duration.Ticks)),
            Metrics = _metrics
        };
    }
}
```

#### Logging & Tracing
```csharp
public class TestLogger
{
    private readonly ILogger _logger;
    
    public TestLogger(ILogger logger)
    {
        _logger = logger;
    }
    
    public void LogTestStart(string testName, string testClass)
    {
        _logger.LogInformation("Starting test: {TestClass}.{TestName}", testClass, testName);
    }
    
    public void LogTestEnd(string testName, string testClass, bool passed, TimeSpan duration)
    {
        var level = passed ? LogLevel.Information : LogLevel.Error;
        _logger.Log(level, "Test {TestClass}.{TestName} completed in {Duration} - Status: {Status}", 
            testClass, testName, duration, passed ? "PASSED" : "FAILED");
    }
    
    public void LogTestError(string testName, string testClass, Exception exception)
    {
        _logger.LogError(exception, "Test {TestClass}.{TestName} failed with error", testClass, testName);
    }
}
```

### Health Monitoring

#### Service Health Checks
```csharp
public class ServiceHealthMonitor
{
    public async Task<HealthStatus> CheckMongoDbHealthAsync(IContainer container)
    {
        try
        {
            var connectionString = GetMongoConnectionString(container);
            var client = new MongoClient(connectionString);
            
            await client.GetDatabase("admin").RunCommandAsync<BsonDocument>("{ping: 1}");
            return HealthStatus.Healthy;
        }
        catch (Exception ex)
        {
            return new HealthStatus(HealthStatus.Unhealthy, ex.Message);
        }
    }
    
    public async Task<HealthStatus> CheckRedisHealthAsync(IContainer container)
    {
        try
        {
            var connectionString = GetRedisConnectionString(container);
            var redis = ConnectionMultiplexer.Connect(connectionString);
            
            var db = redis.GetDatabase();
            await db.PingAsync();
            return HealthStatus.Healthy;
        }
        catch (Exception ex)
        {
            return new HealthStatus(HealthStatus.Unhealthy, ex.Message);
        }
    }
}
```

---

## 🚀 Deployment & CI/CD

### CI/CD Integration

#### GitHub Actions Integration
```yaml
name: Functional Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '7.0.x'
      - name: Setup Docker
        uses: docker/setup-buildx-action@v2
      - name: Run Functional Tests
        run: |
          cd Ops.FunctionalTests
          chmod +x *.sh
          ./run-functional-tests.sh
```

#### Azure DevOps Integration
```yaml
trigger:
  - main
  - develop

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: UseDotNet@2
    inputs:
      version: '7.0.x'
      
  - task: Docker@2
    inputs:
      containerRegistry: 'docker-hub'
      repository: 'mongo'
      command: 'pull'
      
  - script: |
      cd Ops.FunctionalTests
      chmod +x *.sh
      ./run-functional-tests.sh
    displayName: 'Run Functional Tests'
```

### Environment Configuration

#### Configuration Management
```csharp
public class TestConfigurationManager
{
    public static TestConfiguration LoadConfiguration()
    {
        var configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json", optional: true)
            .AddJsonFile("appsettings.Development.json", optional: true)
            .AddEnvironmentVariables()
            .Build();
            
        return new TestConfiguration
        {
            MongoDbConnectionString = configuration["MongoDb:ConnectionString"],
            RedisConnectionString = configuration["Redis:ConnectionString"],
            WireMockPort = int.Parse(configuration["WireMock:Port"] ?? "0"),
            TestTimeout = TimeSpan.FromSeconds(int.Parse(configuration["Test:TimeoutSeconds"] ?? "300"))
        };
    }
}
```

#### Environment-Specific Settings
```json
{
  "Test": {
    "TimeoutSeconds": 300,
    "RetryCount": 3,
    "ParallelExecution": true
  },
  "Containers": {
    "MongoDb": {
      "Image": "mongo:7.0",
      "Port": 27017,
      "StartupTimeout": 30
    },
    "Redis": {
      "Image": "redis:7-alpine",
      "Port": 6379,
      "StartupTimeout": 15
    }
  },
  "Mocking": {
    "WireMock": {
      "Port": 0,
      "AdminPort": 0,
      "StartupTimeout": 10
    }
  }
}
```

---

## 📝 Conclusion

The `Ops.FunctionalTests` project provides a robust, scalable, and maintainable foundation for functional testing of the Ops application. By following established patterns and best practices, it ensures:

- **Reliability**: Consistent test execution across environments
- **Performance**: Optimized resource usage and parallel execution
- **Maintainability**: Clear structure and reusable components
- **Security**: Proper isolation and permission management
- **Observability**: Comprehensive monitoring and logging

This documentation serves as a comprehensive guide for developers, test engineers, and DevOps professionals working with the functional testing suite.

---

## 📋 Complete Test Case Example

### End-to-End Functional Test Implementation

This section demonstrates how all the patterns and best practices come together in a complete, real-world test case.

#### Complete Test Class Example
```csharp
[Collection("FunctionalTests")]
public class PendingEcRepOrderFlowEndToEndTests : BaseFunctionalTest, IAsyncLifetime
{
    private readonly TestDataManager _testDataManager;
    private readonly WireMockManager _wireMockManager;
    private readonly string _testDatabaseName;
    private readonly string _testCollectionName;
    
    public PendingEcRepOrderFlowEndToEndTests()
    {
        _testDataManager = new TestDataManager(MongoClient);
        _wireMockManager = new WireMockManager();
        _testDatabaseName = $"test_pending_ec_flow_{Guid.NewGuid():N}";
        _testCollectionName = "OrderList";
    }
    
    public async Task InitializeAsync()
    {
        // Setup test environment
        await _testDataManager.CreateTestDatabaseAsync(_testDatabaseName);
        await _testDataManager.CreateTestCollectionAsync(_testDatabaseName, _testCollectionName);
        
        // Start WireMock server for DAS service simulation
        await _wireMockManager.StartServerAsync();
        
        // Configure service dependencies
        ConfigureTestServices();
    }
    
    public async Task DisposeAsync()
    {
        // Cleanup test data
        await _testDataManager.CleanupAsync();
        
        // Stop WireMock server
        _wireMockManager.StopServer();
    }
    
    [Fact]
    public async Task PendingEcRepOrderFlow_CompleteWorkflow_ShouldProcessOrdersSuccessfully()
    {
        // Arrange - Create comprehensive test scenario
        var testScenario = AdvancedTestDataFactory.CreateBusinessScenario("high-volume-station");
        
        // Setup test data in database
        await SetupTestDataInDatabaseAsync(testScenario);
        
        // Configure WireMock stubs for external service calls
        ConfigureWireMockStubs(testScenario);
        
        // Create service instance with real dependencies
        var service = CreateServiceWithRealDependencies();
        
        // Act - Execute the complete workflow
        var stopwatch = Stopwatch.StartNew();
        var result = await service.GetNewWocOrders(new GetNewWocOrdersRequest
        {
            StationId = TestStationId,
            IncludeProcessingOrders = true,
            MaxOrderCount = 100
        });
        stopwatch.Stop();
        
        // Assert - Validate complete workflow results
        await ValidateWorkflowResultsAsync(result, testScenario, stopwatch.Elapsed);
        
        // Verify external service interactions
        VerifyExternalServiceInteractions(testScenario);
        
        // Validate data consistency
        await ValidateDataConsistencyAsync(testScenario);
    }
    
    [Theory]
    [InlineData("mixed-order-types", 70, 5)]
    [InlineData("error-scenario", 5, 2)]
    [InlineData("high-volume-station", 100, 10)]
    public async Task PendingEcRepOrderFlow_WithDifferentScenarios_ShouldHandleCorrectly(
        string scenarioName, int expectedOrderCount, int expectedMinutes)
    {
        // Arrange
        var testScenario = AdvancedTestDataFactory.CreateBusinessScenario(scenarioName);
        await SetupTestDataInDatabaseAsync(testScenario);
        ConfigureWireMockStubs(testScenario);
        var service = CreateServiceWithRealDependencies();
        
        // Act
        var result = await service.GetNewWocOrders(new GetNewWocOrderRequest
        {
            StationId = TestStationId,
            IncludeProcessingOrders = false
        });
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal(expectedOrderCount, result.RepOrderNumbers.Length);
        
        if (testScenario.ShouldThrowException)
        {
            // Verify error handling
            Assert.Contains("error", result.Status.ToLower());
        }
        else
        {
            // Verify successful processing
            Assert.Equal("SUCCESS", result.Status);
        }
    }
    
    [Fact]
    public async Task PendingEcRepOrderFlow_WithConcurrentRequests_ShouldHandleCorrectly()
    {
        // Arrange
        var testScenario = AdvancedTestDataFactory.CreateBusinessScenario("high-volume-station");
        await SetupTestDataInDatabaseAsync(testScenario);
        var service = CreateServiceWithRealDependencies();
        
        var requests = Enumerable.Range(0, 5).Select(i => new GetNewWocOrdersRequest
        {
            StationId = TestStationId + (ulong)i,
            IncludeProcessingOrders = true
        }).ToArray();
        
        // Act - Execute concurrent requests
        var tasks = requests.Select(request => service.GetNewWocOrders(request));
        var results = await Task.WhenAll(tasks);
        
        // Assert - All requests should complete successfully
        Assert.All(results, result => Assert.NotNull(result));
        Assert.All(results, result => Assert.Equal("SUCCESS", result.Status));
        
        // Verify no data corruption occurred
        await ValidateDataIntegrityAsync();
    }
    
    private async Task SetupTestDataInDatabaseAsync(TestScenario scenario)
    {
        var database = MongoClient.GetDatabase(_testDatabaseName);
        var collection = database.GetCollection<OrderList>(_testCollectionName);
        
        // Insert test orders
        if (scenario.Orders.Any())
        {
            await collection.InsertManyAsync(scenario.Orders);
        }
        
        // Insert revision windows
        if (scenario.RevisionWindows.Any())
        {
            var revisionCollection = database.GetCollection<RevisionWindowManager>("RevisionWindowManager");
            await revisionCollection.InsertManyAsync(scenario.RevisionWindows);
        }
        
        // Verify data was inserted correctly
        var orderCount = await collection.CountDocumentsAsync(FilterDefinition<OrderList>.Empty);
        Assert.Equal(scenario.Orders.Count, orderCount);
    }
    
    private void ConfigureWireMockStubs(TestScenario scenario)
    {
        var server = _wireMockManager.GetServer();
        
        // Configure OData metadata response
        server.Given(Request.Create()
            .WithPath("/odata")
            .UsingGet())
            .RespondWith(Response.Create()
                .WithBody(GetODataMetadata())
                .WithHeader("Content-Type", "application/xml"));
        
        // Configure revision window responses
        foreach (var revisionWindow in scenario.RevisionWindows)
        {
            server.Given(Request.Create()
                .WithPath($"/odata/RevisionWindowManager")
                .WithParam("$filter", $"StationId eq {revisionWindow.StationId}")
                .UsingGet())
                .RespondWith(Response.Create()
                    .WithBody(JsonSerializer.Serialize(revisionWindow))
                    .WithHeader("Content-Type", "application/json"));
        }
        
        // Configure error responses for error scenarios
        if (scenario.ShouldThrowException)
        {
            server.Given(Request.Create()
                .WithPath("/odata/RevisionWindowManager")
                .UsingGet())
                .RespondWith(Response.Create()
                    .WithStatusCode(500)
                    .WithBody("Internal Server Error"));
        }
    }
    
    private IPendingEcRepOrderFlow CreateServiceWithRealDependencies()
    {
        var services = new ServiceCollection();
        
        // Add real MongoDB connection
        services.AddSingleton<IMongoClient>(MongoClient);
        services.AddSingleton<INoSqlDal>(sp => new NoSqlDal(
            sp.GetRequiredService<IMongoClient>(),
            _testDatabaseName));
        
        // Add real DAS helper with WireMock URL
        services.AddHttpClient("DAS", client =>
        {
            client.BaseAddress = new Uri(_wireMockManager.GetServer().Urls.First());
        });
        services.AddSingleton<IDASHelper, DASHelper>();
        
        // Add mock Kafka producer (we don't want to actually send messages in tests)
        var mockKafkaProducer = new Mock<IKafkaProducer>();
        mockKafkaProducer.Setup(x => x.ProduceAsync(It.IsAny<KafkaMessage>()))
            .Returns(Task.CompletedTask);
        services.AddSingleton(mockKafkaProducer.Object);
        
        // Add logging
        services.AddLogging(builder => builder.AddConsole());
        
        // Add the service under test
        services.AddScoped<IPendingEcRepOrderFlow, PendingEcRepOrderFlowService>();
        
        var serviceProvider = services.BuildServiceProvider();
        return serviceProvider.GetRequiredService<IPendingEcRepOrderFlow>();
    }
    
    private async Task ValidateWorkflowResultsAsync(
        GetNewWocOrdersResponse result, 
        TestScenario scenario, 
        TimeSpan processingTime)
    {
        // Validate response structure
        Assert.NotNull(result);
        Assert.Equal("SUCCESS", result.Status);
        Assert.Equal(scenario.ExpectedOrderCount, result.RepOrderNumbers.Length);
        
        // Validate processing time (with tolerance)
        var expectedTime = scenario.ExpectedProcessingTime;
        var tolerance = TimeSpan.FromMinutes(2);
        Assert.True(processingTime >= expectedTime - tolerance && 
                   processingTime <= expectedTime + tolerance, 
                   $"Processing time {processingTime} was not within expected range {expectedTime} ± {tolerance}");
        
        // Validate order data
        foreach (var orderNumber in result.RepOrderNumbers)
        {
            var order = await GetOrderFromDatabaseAsync(orderNumber);
            Assert.NotNull(order);
            Assert.Equal(TestStationId, order.StationId);
            Assert.Equal("PENDING", order.DownloadingStatus);
        }
    }
    
    private void VerifyExternalServiceInteractions(TestScenario scenario)
    {
        var server = _wireMockManager.GetServer();
        
        // Verify OData metadata was requested
        server.Verify(Request.Create().WithPath("/odata"), 1);
        
        // Verify revision window requests for each station
        foreach (var revisionWindow in scenario.RevisionWindows)
        {
            server.Verify(Request.Create()
                .WithPath("/odata/RevisionWindowManager")
                .WithParam("$filter", $"StationId eq {revisionWindow.StationId}"), 1);
        }
    }
    
    private async Task ValidateDataConsistencyAsync(TestScenario scenario)
    {
        var database = MongoClient.GetDatabase(_testDatabaseName);
        var collection = database.GetCollection<OrderList>(_testCollectionName);
        
        // Verify no duplicate orders were created
        var allOrders = await collection.Find(FilterDefinition<OrderList>.Empty).ToListAsync();
        var orderNumbers = allOrders.Select(o => o.OrderNumber).ToList();
        var uniqueOrderNumbers = orderNumbers.Distinct().ToList();
        
        Assert.Equal(orderNumbers.Count, uniqueOrderNumbers.Count);
        
        // Verify order statuses are consistent
        var pendingOrders = allOrders.Where(o => o.DownloadingStatus == "PENDING").ToList();
        Assert.Equal(scenario.ExpectedOrderCount, pendingOrders.Count);
    }
    
    private async Task ValidateDataIntegrityAsync()
    {
        var database = MongoClient.GetDatabase(_testDatabaseName);
        var collection = database.GetCollection<OrderList>(_testCollectionName);
        
        // Verify database connection is still valid
        var count = await collection.CountDocumentsAsync(FilterDefinition<OrderList>.Empty);
        Assert.True(count >= 0, "Database connection should remain valid");
        
        // Verify no data corruption occurred
        var allOrders = await collection.Find(FilterDefinition<OrderList>.Empty).ToListAsync();
        Assert.All(allOrders, order => Assert.True(order.Id > 0));
        Assert.All(allOrders, order => Assert.NotNull(order.OrderNumber));
    }
    
    private async Task<OrderList> GetOrderFromDatabaseAsync(string orderNumber)
    {
        var database = MongoClient.GetDatabase(_testDatabaseName);
        var collection = database.GetCollection<OrderList>(_testCollectionName);
        
        var filter = Builders<OrderList>.Filter.Eq(o => o.OrderNumber, orderNumber);
        return await collection.Find(filter).FirstOrDefaultAsync();
    }
    
    private string GetODataMetadata()
    {
        // Return minimal OData metadata for testing
        return @"<?xml version=""1.0"" encoding=""utf-8""?>
<edmx:Edmx Version=""4.0"" xmlns:edmx=""http://docs.oasis-open.org/odata/ns/edmx"">
  <edmx:DataServices>
    <Schema Namespace=""AnnaUas.Models"" xmlns=""http://docs.oasis-open.org/odata/ns/edm"">
      <EntityType Name=""RevisionWindowManager"">
        <Key>
          <PropertyRef Name=""Id"" />
        </Key>
        <Property Name=""Id"" Type=""Edm.Int32"" Nullable=""false"" />
        <Property Name=""StationId"" Type=""Edm.Int64"" Nullable=""false"" />
        <Property Name=""RevisionState"" Type=""Edm.String"" />
      </EntityType>
    </Schema>
  </edmx:DataServices>
</edmx:Edmx>";
    }
}
```

#### Test Execution and Results

**Running the Complete Test Suite:**
```bash
# Run all functional tests
dotnet test Ops.FunctionalTests --filter "Category=FunctionalTests" --verbosity normal

# Run specific test class
dotnet test Ops.FunctionalTests --filter "FullyQualifiedName~PendingEcRepOrderFlowEndToEndTests" --verbosity normal

# Run with detailed output
dotnet test Ops.FunctionalTests --logger "console;verbosity=detailed" --verbosity normal
```

**Expected Test Output:**
```
Test Run Successful.
Total tests: 3
     Passed: 3
     Failed: 0
     Skipped: 0

Test execution time: 45.2345 seconds
```

**Key Benefits of This Approach:**
1. **Comprehensive Coverage**: Tests the entire workflow from start to finish
2. **Real Infrastructure**: Uses actual containers and databases
3. **External Service Simulation**: WireMock provides realistic external service behavior
4. **Data Validation**: Ensures data consistency and integrity
5. **Performance Testing**: Measures and validates processing times
6. **Concurrency Testing**: Validates system behavior under load
7. **Error Handling**: Tests both success and failure scenarios
8. **Maintainability**: Clear structure and reusable components

---

**Document Version:** 1.0  
**Last Updated:** $(date)  
**Maintainer:** Development Team  
**Review Cycle:** Quarterly
