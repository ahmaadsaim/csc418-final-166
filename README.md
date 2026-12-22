# ShopCalc

ShopCalc is a Java 17 application built with Maven. It calculates scores through the `/score` endpoint using a personalized formula.

This repository includes a Dockerfile, a GitHub Actions workflow for Maven tests and Docker image builds, and a Jenkins pipeline for building, testing, packaging, and deploying the application.

## Project Information

| Property | Value |
|----------|-------|
| Registration Number | FA23-BSE-166 |
| Java Version | 17 |
| Build Tool | Maven |
| Containerization | Docker |
| CI/CD | GitHub Actions and Jenkins |
| Application Port | 8080 |
| Docker Host Port | 8166 |

## Score Formula

The `/score` endpoint uses the following formula:

```text
score(x) = 6x + 10
```

## Run Locally

### 1. Run the Tests

```bash
mvn -B test
```

### 2. Build the Application

```bash
mvn -B package -DskipTests
```

### 3. Run the JAR

```bash
java -jar target/shopcalc.jar
```

The application will be available at `http://localhost:8080`.

## Run with Docker

### 1. Build the Docker Image

```bash
docker build -t shopcalc-166:latest .
```

### 2. Start the Container

```bash
docker run -d --name shopcalc-166 -p 8166:8080 -e REG_NO=FA23-BSE-166 shopcalc-166:latest
```

### 3. Verify the Running Container

```bash
docker ps
```

The application will be available at `http://localhost:8166`.

## API Endpoints

| Endpoint | Description | Expected Result |
|----------|-------------|-----------------|
| `/` | Application information | ShopCalc - RegNo: FA23-BSE-166 |
| `/health` | Application health check | OK |
| `/add?a=5&b=3` | Addition | 8 |
| `/subtract?a=5&b=3` | Subtraction | 2 |
| `/multiply?a=5&b=3` | Multiplication | 15 |
| `/divide?a=10&b=2` | Division | 5 |
| `/score?x=5` | Personalized score calculation | 40 |
| `/metrics` | Prometheus metrics | Request counters |

## Test the Score Endpoint

### Example 1

```bash
curl "http://localhost:8166/score?x=5"
```

Expected output:

```text
40
```

### Example 2

```bash
curl "http://localhost:8166/score?x=10"
```

Expected output:

```text
70
```

## Automated Testing

The application includes unit tests for arithmetic operations and the personalized score formula.

| Test Case | Input | Expected Result |
|-----------|-------|-----------------|
| Positive Number | 5 | 40 |
| Zero | 0 | 10 |
| Negative Number | -2 | -2 |

Run all tests using:

```bash
mvn clean test
```

## CI/CD Pipeline

### GitHub Actions

The GitHub Actions workflow automates the following tasks:

- Maven unit testing
- Docker image building

### Jenkins Pipeline

The Jenkins pipeline consists of the following stages:

1. Build
2. Test
3. Package
4. Docker Image Build
5. Manual Approval
6. Deployment to AWS EC2

## Monitoring

The application exposes Prometheus-compatible request counters through the `/metrics` endpoint.

```bash
curl "http://localhost:8166/metrics"
```

## Technologies Used

- Java 17
- Apache Maven
- JUnit 5
- Docker
- GitHub Actions
- Jenkins
- AWS EC2
- Prometheus
