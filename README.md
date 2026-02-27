# JMeter Performance Testing Framework

A comprehensive JMeter performance testing framework for the [Restful-Booker API](https://restful-booker.herokuapp.com), built with Maven and parameterized test plans for smoke, load, and stress testing.

## Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| Apache JMeter | 5.6.3 | Performance testing engine |
| jmeter-maven-plugin | 3.8.0 | Maven integration |
| Java | 11 | Runtime |
| Maven | 3.x | Build & execution |

## Project Structure

```
src/test/
├── jmeter/                  # JMeter test plans (.jmx)
│   ├── auth-test.jmx        # Authentication endpoint testing
│   ├── booking-crud.jmx     # Full CRUD lifecycle
│   ├── read-load.jmx        # Read throughput testing
│   ├── write-load.jmx       # Write operations load
│   ├── stress-test.jmx      # High concurrency stress test
│   └── mixed-workload.jmx   # Mixed traffic simulation
└── resources/               # Test data
    ├── users.csv             # Authentication credentials
    └── bookings.csv          # Booking payload data
```

## Test Plans

| Plan | Endpoints | Description |
|------|-----------|-------------|
| `auth-test.jmx` | POST /auth | Auth latency and throughput with CSV params |
| `booking-crud.jmx` | All CRUD | auth → create → read → update → delete with Transaction Controllers |
| `read-load.jmx` | GET /booking, GET /booking/:id | Read throughput + filtering by name and date |
| `write-load.jmx` | POST, PUT, DELETE | Write operations with setUp Thread Group for auth |
| `stress-test.jmx` | Mixed | High thread count (200 threads) stress testing |
| `mixed-workload.jmx` | All | 40% readers + 40% writers + 20% deleters |

## Test Profiles

| Profile | Threads | Ramp-up | Duration |
|---------|---------|---------|----------|
| `smoke` | 5 | 5s | 30s |
| `load` | 50 | 60s | 300s |
| `stress` | 200 | 120s | 300s |

## Prerequisites

- Java 11 or higher
- Maven 3.x

## Running Tests

### Smoke Test (default)
```bash
mvn verify -P smoke -Djmeter.test.file=auth-test.jmx
mvn verify -P smoke -Djmeter.test.file=booking-crud.jmx
```

### Load Test
```bash
mvn verify -P load -Djmeter.test.file=read-load.jmx
mvn verify -P load -Djmeter.test.file=write-load.jmx
```

### Stress Test
```bash
mvn verify -P stress -Djmeter.test.file=stress-test.jmx
```

### Mixed Workload
```bash
mvn verify -P load -Djmeter.test.file=mixed-workload.jmx
```

### Custom Parameters
```bash
mvn verify -Djmeter.test.file=booking-crud.jmx -Dthreads=25 -Drampup=30 -Dduration=120
```

## Reports

After test execution, reports are generated automatically:

- **HTML Dashboard**: `target/jmeter/reports/` - JMeter HTML dashboard with graphs and statistics
- **CSV Results**: `target/jmeter/results/` - Raw CSV results for further analysis

## Test Plan Features

- **Parameterized**: All thread counts, ramp-up, and duration configurable via Maven profiles or CLI
- **CSV Data Driven**: Booking payloads loaded from CSV files
- **Token Management**: Automatic auth token extraction and reuse via JSON Extractor
- **Transaction Controllers**: CRUD operations grouped for accurate transaction metrics
- **Response Assertions**: Status code validation on all requests
- **setUp Thread Groups**: Pre-test authentication for write operations

## CI/CD

GitHub Actions workflow runs automatically:
- **On push/PR to main**: Smoke tests (auth + booking-crud)
- **Manual dispatch**: Select test plan + profile (smoke/load/stress)

## Related Projects

This project is part of a complete testing portfolio:

1. [Playwright E2E Testing Framework](https://github.com/paoquiroz/playwright-e2e-testing-framework) - End-to-end tests
2. [Playwright API Testing Framework](https://github.com/paoquiroz/playwright-api-testing-framework) - API tests
3. [k6 Performance Testing Framework](https://github.com/paoquiroz/k6-performance-testing-framework) - Performance tests
4. [Selenium UI Testing Framework](https://github.com/paoquiroz/selenium-ui-testing-framework) - Cross-browser UI tests
5. **JMeter Performance Testing Framework** (this project) - Load & stress tests

## License

MIT License - see [LICENSE](LICENSE) for details.
