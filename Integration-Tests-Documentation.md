# Integration Tests Documentation
## Overview

This document provides comprehensive guidance on implementing integration tests for the NoSqlDal project, specifically focusing on the `AdBreaksQueriesEdgeCaseTests` class. The integration tests ensure that the data access layer works correctly with real MongoDB and Redis containers in a controlled test environment.

## Architecture Overview

### Test Infrastructure Components

1. **Test Containers**: Uses Testcontainers library to spin up isolated MongoDB and Redis instances
2. **IntegrationTestWebAppFactory**: Manages the lifecycle of test containers and service configuration
3. **TestAnnaNoSqlDal**: Custom implementation for test-specific database interactions
4. **Test Helpers**: Utility classes for creating test data and assertions

### Key Technologies Used

- **Testcontainers**: For isolated, disposable test databases
- **MongoDB.Driver**: For MongoDB operations
- **FluentAssertions**: For readable test assertions
- **xUnit**: Testing framework with async support
- **Microsoft.Extensions.DependencyInjection**: For service configuration

## Selected Test Case: `GetAdbreaksAsync_WithNullDateRanges_ShouldReturnAllAdBreaksForStation`

This test case was carefully selected to demonstrate the complete integration testing approach and serves as a comprehensive template for other integration tests. It showcases multiple testing aspects in a single, well-structured test.

### Test Case Analysis

```csharp
[Fact]
public async Task GetAdbreaksAsync_WithNullDateRanges_ShouldReturnAllAdBreaksForStation()
{
    // Arrange
    var request = new InventoryWeeklyUnitsRequestUsingStationName
    {
        StationName = "EdgeCaseStation",
        Ranges = null!
    };

    // Act
    var result = await _noSqlDal.GetAdbreaksAsync(request);

    // Assert
    result.Should().NotBeNull();
    result.Should().HaveCount(4); // 4 non-deleted ad breaks for EdgeCaseStation (5 total - 1 deleted)
    result.Should().OnlyContain(x => x.StationName == "EdgeCaseStation");
    result.Should().OnlyContain(x => x.IsDeleted != true); // Should not contain deleted records
}
```

### Selection Criteria and Why This Test Case Was Chosen

This test case was selected based on the following comprehensive evaluation criteria:

#### 1. **Edge Case Coverage**
- **Null Parameter Handling**: Tests how the system behaves when `Ranges` parameter is null
- **Boundary Condition Testing**: Validates system behavior at parameter boundaries
- **Defensive Programming**: Ensures the system gracefully handles unexpected input

#### 2. **Real Database Integration**
- **Actual MongoDB Operations**: Uses real database queries, not mocked operations
- **Data Persistence**: Tests against persisted test data in the database
- **Connection Management**: Validates database connection and query execution

#### 3. **Business Logic Validation**
- **Data Filtering**: Verifies that deleted records are properly excluded from results
- **Station-Specific Queries**: Ensures filtering by station name works correctly
- **Data Integrity**: Confirms business rules are enforced at the data access layer

#### 4. **Comprehensive Assertion Strategy**
- **Multiple Validation Points**: Tests multiple aspects of the result
- **Count Verification**: Ensures correct number of records returned
- **Content Validation**: Verifies specific data properties
- **Business Rule Enforcement**: Confirms deleted records are filtered out

#### 5. **Test Data Complexity**
- **Mixed Data States**: Includes both active and deleted records
- **Predictable Results**: Uses known test data for reliable assertions
- **Realistic Scenarios**: Mirrors real-world data conditions

#### 6. **Performance and Reliability**
- **Deterministic Results**: Uses fixed test data for consistent outcomes
- **Efficient Execution**: Minimal setup required for maximum test value
- **Clear Success Criteria**: Well-defined pass/fail conditions

### Integration Testing Principles Demonstrated

This test case exemplifies several key integration testing principles:

1. **End-to-End Testing**: Tests the complete data access flow from request to response
2. **Data State Management**: Validates system behavior with different data states
3. **Error Resilience**: Ensures system handles edge cases gracefully
4. **Business Rule Compliance**: Verifies core business logic is correctly implemented
5. **Test Isolation**: Uses isolated test data to prevent interference
6. **Maintainable Assertions**: Clear, readable assertions that document expected behavior

## How Integration Tests Work: Component Connections and Data Flow

### Integration Test Architecture Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           INTEGRATION TEST FLOW                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. Test Container Setup                                                    │
│     ┌─────────────┐    ┌─────────────┐                                     │
│     │   MongoDB   │    │    Redis    │                                     │
│     │  Container  │    │  Container  │                                     │
│     └─────────────┘    └─────────────┘                                     │
│           │                    │                                            │
│           └────────────────────┼────────────────────────────────────────────┘
│                                │                                            │
│  2. Service Configuration                                                    │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │              IntegrationTestWebAppFactory                           │ │
│     │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────┐  │ │
│     │  │   AnnaConfig    │  │  ServiceCollection │  │  TestAnnaNoSqlDal  │  │ │
│     │  │   (Test Setup)  │  │  (DI Container)  │  │  (Custom DAL)      │  │ │
│     │  └─────────────────┘  └─────────────────┘  └─────────────────────┘  │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
│                                │                                            │
│  3. Test Data Lifecycle                                                      │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │                    Test Data Management                             │ │
│     │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────────┐  │ │
│     │  │ Initialize  │  │   Create    │  │         Cleanup             │  │ │
│     │  │   Async     │  │ Test Data   │  │         Async               │  │ │
│     │  └─────────────┘  └─────────────┘  └─────────────────────────────┘  │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
│                                │                                            │
│  4. Test Execution Flow                                                      │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │                    Test Method Execution                            │ │
│     │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────────┐  │ │
│     │  │   Arrange   │  │     Act     │  │         Assert              │  │ │
│     │  │ (Setup Data)│  │ (Call DAL)  │  │    (Verify Results)         │  │ │
│     │  └─────────────┘  └─────────────┘  └─────────────────────────────┘  │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Detailed Component Integration Flow

#### Phase 1: Infrastructure Setup (IntegrationTestWebAppFactory)

```csharp
// 1. Container Initialization
public async Task InitializeAsync()
{
    // Start isolated test containers
    await _mongoDbContainer.StartAsync();
    await _redisContainer.StartAsync();
    
    // 2. Service Configuration
    var services = new ServiceCollection();
    
    // 3. Database Connection Setup
    var mongoClient = new MongoDB.Driver.MongoClient(_mongoDbContainer.GetConnectionString());
    var database = mongoClient.GetDatabase("testdb");
    
    // 4. Dependency Injection Configuration
    services.AddSingleton<AnnaNoSqlDal, TestAnnaNoSqlDal>();
    services.AddSingleton<IMongoCollection<AdBreaks>>(
        database.GetCollection<AdBreaks>("AdBreaks"));
    
    // 5. Service Provider Creation
    _serviceProvider = services.BuildServiceProvider();
}
```

**Integration Points:**
- **Container Management**: Testcontainers provide isolated, disposable database instances
- **Connection Strings**: Real database connections are established
- **Service Registration**: Actual services are registered in DI container
- **Database Collections**: Real MongoDB collections are created and injected

#### Phase 2: Test Data Lifecycle (Test Class)

```csharp
// 1. Test Class Initialization
public async Task InitializeAsync()
{
    // Clean existing data to ensure isolation
    await _adBreaksCollection.DeleteManyAsync(FilterDefinition<AdBreaks>.Empty);
    
    // Create test data with known state
    await CreateEdgeCaseTestData();
}

// 2. Test Data Creation
private async Task CreateEdgeCaseTestData()
{
    var edgeCaseAdBreaks = new List<AdBreaks>
    {
        CreateAdBreak("edge-break-1", "EdgeCaseStation", 3001, TestBaseDate.AddDays(-2), "Edge Case Program 1"),
        CreateAdBreak("edge-break-4", "EdgeCaseStation", 3001, TestBaseDate.AddDays(1), "Edge Case Program 4", true), // Deleted record
        // ... more test data
    };

    // Insert into real database
    await _adBreaksCollection.InsertManyAsync(_testAdBreaks);
}
```

**Integration Points:**
- **Real Database Operations**: Actual MongoDB insert operations
- **Data Persistence**: Test data is stored in the database
- **State Management**: Mixed data states (active/deleted records)
- **Isolation**: Clean slate before each test

#### Phase 3: Test Execution (Individual Test Method)

```csharp
[Fact]
public async Task GetAdbreaksAsync_WithNullDateRanges_ShouldReturnAllAdBreaksForStation()
{
    // ARRANGE: Prepare test request
    var request = new InventoryWeeklyUnitsRequestUsingStationName
    {
        StationName = "EdgeCaseStation",
        Ranges = null!  // Edge case: null parameter
    };

    // ACT: Execute real database query through DAL
    var result = await _noSqlDal.GetAdbreaksAsync(request);

    // ASSERT: Verify complete integration flow
    result.Should().NotBeNull();
    result.Should().HaveCount(4); // Verify data filtering
    result.Should().OnlyContain(x => x.StationName == "EdgeCaseStation"); // Verify station filtering
    result.Should().OnlyContain(x => x.IsDeleted != true); // Verify business logic
}
```

**Integration Points:**
- **Real DAL Call**: Actual `AnnaNoSqlDal` method execution
- **Database Query**: Real MongoDB query execution
- **Business Logic**: Actual filtering and data processing
- **Result Validation**: Complete end-to-end verification

### Data Flow Through Integration Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        INTEGRATION DATA FLOW                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Test Request                                                               │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │   Test Method   │                                                        │
│  │   (Arrange)     │                                                        │
│  └─────────────────┘                                                        │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │   AnnaNoSqlDal  │                                                        │
│  │   (Business     │                                                        │
│  │    Logic)       │                                                        │
│  └─────────────────┘                                                        │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │  MongoDB Query  │                                                        │
│  │   (Data Access) │                                                        │
│  └─────────────────┘                                                        │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │   MongoDB DB    │                                                        │
│  │   (Test Data)   │                                                        │
│  └─────────────────┘                                                        │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │   Query Result  │                                                        │
│  │   (Raw Data)    │                                                        │
│  └─────────────────┘                                                        │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │  Business Logic │                                                        │
│  │   (Filtering)   │                                                        │
│  └─────────────────┘                                                        │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │  Test Assertion │                                                        │
│  │   (Validation)  │                                                        │
│  └─────────────────┘                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Integration Connections

#### 1. **Container-to-Service Connection**
```csharp
// MongoDB container provides real connection string
var connectionString = _mongoDbContainer.GetConnectionString();

// Service uses real connection for database operations
var mongoClient = new MongoDB.Driver.MongoClient(connectionString);
var database = mongoClient.GetDatabase("testdb");
```

#### 2. **Service-to-DAL Connection**
```csharp
// Real DAL is injected with real database connection
services.AddSingleton<AnnaNoSqlDal, TestAnnaNoSqlDal>();
services.AddSingleton<IMongoCollection<AdBreaks>>(
    database.GetCollection<AdBreaks>("AdBreaks"));
```

#### 3. **DAL-to-Database Connection**
```csharp
// DAL executes real MongoDB queries
public async Task<List<AdBreaks>> GetAdbreaksAsync(InventoryWeeklyUnitsRequestUsingStationName request)
{
    // Real MongoDB filter and query execution
    var filter = Builders<AdBreaks>.Filter.And(
        Builders<AdBreaks>.Filter.Eq(x => x.StationName, request.StationName),
        Builders<AdBreaks>.Filter.Ne(x => x.IsDeleted, true)
    );
    
    return await _adBreaksCollection.Find(filter).ToListAsync();
}
```

#### 4. **Test-to-Data Connection**
```csharp
// Test creates real data in database
await _adBreaksCollection.InsertManyAsync(_testAdBreaks);

// Test queries real data through DAL
var result = await _noSqlDal.GetAdbreaksAsync(request);
```

### Why This Forms a True Integration Test

1. **Real Infrastructure**: Uses actual MongoDB and Redis containers, not mocks
2. **Real Data Persistence**: Test data is stored and retrieved from database
3. **Real Business Logic**: Actual DAL methods execute with real queries
4. **Real Error Handling**: Database connection issues, query failures, etc.
5. **Real Performance**: Actual database query performance and connection management
6. **Real Data Integrity**: Database constraints, indexing, and data relationships
7. **End-to-End Flow**: Complete request-to-response cycle through all layers

## Integration Test Setup Guide

### 1. Test Class Structure

```csharp
[Collection("Edge Case Tests")]
[Trait("Category", "Edge Cases")]
public class AdBreaksQueriesEdgeCaseTests : IClassFixture<IntegrationTestWebAppFactory>, IAsyncLifetime
{
    private readonly IntegrationTestWebAppFactory _factory;
    private readonly AnnaNoSqlDal _noSqlDal;
    private readonly IMongoCollection<AdBreaks> _adBreaksCollection;
    
    private readonly List<AdBreaks> _testAdBreaks = new();
    private readonly List<string> _testAdBreakIds = new();
}
```

### 2. Constructor and Dependency Injection

```csharp
public AdBreaksQueriesEdgeCaseTests(IntegrationTestWebAppFactory factory)
{
    _factory = factory;
    _noSqlDal = factory.Services.GetRequiredService<AnnaNoSqlDal>();
    _adBreaksCollection = factory.Services.GetRequiredService<IMongoCollection<AdBreaks>>();
}
```

### 3. Test Data Lifecycle Management

#### Initialization
```csharp
public async Task InitializeAsync()
{
    // Clean up any existing data first
    await _adBreaksCollection.DeleteManyAsync(FilterDefinition<AdBreaks>.Empty);
    
    await CreateEdgeCaseTestData();
}
```

#### Cleanup
```csharp
public async Task DisposeAsync()
{
    await CleanupTestData();
}
```

## Test Data Management

### Creating Test Data

```csharp
private async Task CreateEdgeCaseTestData()
{
    // Create edge case test data
    var edgeCaseAdBreaks = new List<AdBreaks>
    {
        CreateAdBreak("edge-break-1", "EdgeCaseStation", 3001, TestBaseDate.AddDays(-2), "Edge Case Program 1"),
        CreateAdBreak("edge-break-2", "EdgeCaseStation", 3001, TestBaseDate.AddDays(-1), "Edge Case Program 2"),
        CreateAdBreak("edge-break-3", "EdgeCaseStation", 3001, TestBaseDate, "Edge Case Program 3"),
        CreateAdBreak("edge-break-4", "EdgeCaseStation", 3001, TestBaseDate.AddDays(1), "Edge Case Program 4", true), // Deleted record
        CreateAdBreak("edge-break-5", "EdgeCaseStation", 3001, TestBaseDate.AddDays(2), "Edge Case Program 5")
    };

    _testAdBreaks.AddRange(edgeCaseAdBreaks);
    _testAdBreakIds.AddRange(_testAdBreaks.Select(x => x.Id));

    // Insert test data
    await _adBreaksCollection.InsertManyAsync(_testAdBreaks);
}
```

### Test Data Factory Methods

```csharp
private static AdBreaks CreateAdBreak(string id, string stationName, ulong stationId, DateTime breakDate, string programName, bool isDeleted = false)
{
    return new AdBreaks
    {
        Id = id,
        StationName = stationName,
        StationId = stationId,
        BreakDate = breakDate,
        BreakStartTime = TimeSpan.FromHours(8),
        BreakEndTime = TimeSpan.FromHours(8).Add(TimeSpan.FromMinutes(2)),
        ProgramStartTime = TimeSpan.FromHours(7).Add(TimeSpan.FromMinutes(30)),
        BreakLength = 120,
        ProgramLength = 3600,
        ProgramName = programName,
        UniqueProgramName = $"{programName}_{breakDate:yyyyMMdd}",
        GenericProgramName = programName,
        IsDeleted = isDeleted,
        AdBreaksInventory = new List<AdBreaksInventory>
        {
            new()
            {
                InventoryCodeId = 1,
                TotalInventoryDuration = 120,
                AvailableInventoryDuration = 90,
                BreakCodeFmt = "A"
            }
        }
    };
}
```

## Test Infrastructure Setup

### IntegrationTestWebAppFactory

The factory manages the complete test environment:

```csharp
public class IntegrationTestWebAppFactory : IAsyncLifetime
{
    private readonly MongoDbContainer _mongoDbContainer;
    private readonly RedisContainer _redisContainer;
    
    public IntegrationTestWebAppFactory()
    {
        _mongoDbContainer = new MongoDbBuilder()
            .WithImage("mongo:7.0")
            .Build();
            
        _redisContainer = new RedisBuilder()
            .WithImage("redis:7-alpine")
            .Build();
    }
}
```

### Service Configuration

```csharp
public async Task InitializeAsync()
{
    await _mongoDbContainer.StartAsync();
    await _redisContainer.StartAsync();
    
    var services = new ServiceCollection();
    
    // Configure AnnaConfig for testing
    var annaConfig = new AnnaConfig
    {
        Tenant = "test-tenant",
        Region = "us-east-1",
        DataBase = new Database
        {
            MongoDb = new MongoDb
            {
                Name = "testdb",
                Host = _mongoDbContainer.GetConnectionString(),
                PostedDbName = "test-posted-db"
            },
            UseNoSqlDatabase = true
        }
    };

    // Add services
    services.AddSingleton<AnnaNoSqlDal, TestAnnaNoSqlDal>();
    services.AddSingleton<IMongoCollection<AdBreaks>>(
        database.GetCollection<AdBreaks>("AdBreaks"));

    _serviceProvider = services.BuildServiceProvider();
}
```

## Best Practices for Integration Tests

### 1. Test Data Isolation

- **Use unique identifiers**: Ensure test data doesn't conflict
- **Clean up after tests**: Always dispose of test data
- **Use test containers**: Isolate test databases from production

### 2. Test Data Consistency

- **Use fixed dates**: `private static readonly DateTime TestBaseDate = new DateTime(2025, 1, 15);`
- **Predictable data**: Create test data with known values
- **Edge cases**: Include null values, empty strings, special characters

### 3. Assertion Strategy

```csharp
// Multiple assertion points for thorough validation
result.Should().NotBeNull();
result.Should().HaveCount(4); // Verify count
result.Should().OnlyContain(x => x.StationName == "EdgeCaseStation"); // Verify filtering
result.Should().OnlyContain(x => x.IsDeleted != true); // Verify business logic
```

### 4. Error Handling Tests

```csharp
[Fact]
public async Task GetAdbreaksAsync_WithNullRequest_ShouldThrowArgumentNullException()
{
    // Arrange
    InventoryWeeklyUnitsRequestUsingStationName? request = null;

    // Act & Assert
    await Assert.ThrowsAsync<ArgumentNullException>(() => _noSqlDal.GetAdbreaksAsync(request!));
}
```

### 5. Performance Considerations

- **Use test collections**: Group related tests for efficient container reuse
- **Minimize container startup**: Reuse containers across test classes
- **Optimize data setup**: Use bulk operations for test data creation

## Running Integration Tests

### Prerequisites

1. **Docker**: Required for test containers
2. **.NET 7.0**: Development environment
3. **Testcontainers**: NuGet package for container management

### Test Execution

```bash
# Run all integration tests
dotnet test --filter "Category=Edge Cases"

# Run specific test collection
dotnet test --filter "Collection=Edge Case Tests"

# Run with verbose output
dotnet test --verbosity normal
```

### Test Categories

- **Edge Cases**: Boundary conditions and error scenarios
- **Integration**: End-to-end data access testing
- **Performance**: Load and stress testing

## Troubleshooting

### Common Issues

1. **Container startup failures**: Ensure Docker is running
2. **Connection timeouts**: Increase container startup wait time
3. **Test data conflicts**: Use unique identifiers and proper cleanup
4. **Assertion failures**: Verify test data setup and business logic

### Debugging Tips

1. **Enable detailed logging**: Configure logging in test setup
2. **Inspect test data**: Verify data creation in database
3. **Check container logs**: Review container startup and operation logs
4. **Use breakpoints**: Debug test execution step by step

## Conclusion

The integration test approach demonstrated in `AdBreaksQueriesEdgeCaseTests` provides a robust foundation for testing data access layers. Key success factors include:

- **Isolated test environment** using test containers
- **Comprehensive test data management** with proper lifecycle
- **Thorough assertion strategies** covering multiple validation points
- **Edge case coverage** for robust error handling
- **Performance optimization** through efficient test organization

This approach ensures that data access operations work correctly in a production-like environment while maintaining test reliability and performance. 