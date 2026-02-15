# Selenium Grid Test Automation Framework

## 📋 Project Overview

This is a **Selenium Grid-based Test Automation Framework** built with **Java**, **Selenium WebDriver**, and **Cucumber BDD**. The framework is designed to execute tests in parallel across multiple browsers, operating systems, and machines using Selenium Grid architecture for scalable and distributed test execution.

## 🏗️ Project Structure

```
SELENIUM-GRID/
├── Reports/                          # Test execution reports
│   ├── html-reports/                # HTML test reports
│   ├── screenshots/                 # Test screenshots
│   └── logs/                        # Execution logs
├── src/
│   └── test/
│       └── java/
│           ├── common/              # Common utilities and helpers
│           │   ├── BaseTest.java   # Base test class with Grid setup
│           │   ├── GridManager.java # Selenium Grid manager
│           │   ├── ConfigReader.java
│           │   └── ScreenshotUtil.java
│           ├── features/            # Cucumber feature files (.feature)
│           │   ├── login.feature
│           │   ├── search.feature
│           │   └── checkout.feature
│           ├── runner/              # Test runner classes
│           │   ├── LocalRunner.java      # Local execution
│           │   ├── GridRunner.java       # Grid execution
│           │   └── ParallelRunner.java   # Parallel execution
│           ├── stepdefinitions/     # Step definition classes
│           │   ├── LoginSteps.java
│           │   ├── Hooks.java
│           │   └── CommonSteps.java
│           └── workflows/           # Page Objects & Business logic
│               ├── LoginPage.java
│               ├── HomePage.java
│               └── CheckoutPage.java
├── target/                          # Maven build output
├── Configuration.xml                # Grid and test configuration
├── ObjectRepository.json            # Element locators repository
├── TestData.json                    # Test data repository
├── Dockerfile                       # Docker configuration for Grid
├── docker-compose.yml              # Docker Compose for Grid setup
├── pom.xml                         # Maven dependencies
└── .gitignore                      # Git ignore rules
```

## 🛠️ Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **Java** | 11+ | Programming Language |
| **Selenium WebDriver** | 4.x | Browser Automation |
| **Selenium Grid** | 4.x | Distributed Test Execution |
| **Cucumber** | 7.x | BDD Framework |
| **JUnit/TestNG** | Latest | Test Framework |
| **Maven** | 3.6+ | Build & Dependency Management |
| **Docker** | Latest | Grid Containerization |
| **Docker Compose** | Latest | Multi-container Grid Setup |
| **WebDriverManager** | 5.x | Driver Management |

## ✨ Key Features

- ✅ **Selenium Grid 4 Integration**: Distributed test execution across nodes
- ✅ **Parallel Execution**: Run tests concurrently on multiple browsers/OS
- ✅ **Cross-Browser Testing**: Chrome, Firefox, Edge, Safari support
- ✅ **Cross-Platform Testing**: Windows, Linux, macOS
- ✅ **Docker-based Grid**: Easy setup with Docker Compose
- ✅ **Dynamic Node Registration**: Auto-scaling grid nodes
- ✅ **BDD with Cucumber**: Business-readable test scenarios
- ✅ **Comprehensive Reporting**: HTML reports with screenshots
- ✅ **Remote Execution**: Execute tests on remote Grid
- ✅ **Load Balancing**: Automatic distribution of tests

## 🌐 Selenium Grid Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Test Scripts                         │
│                  (Your Framework)                       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│               Selenium Grid Hub                         │
│          (Distributes tests to nodes)                   │
│         http://localhost:4444/wd/hub                    │
└───┬──────────────┬──────────────┬──────────────────────┘
    │              │              │
    ▼              ▼              ▼
┌────────┐    ┌────────┐    ┌────────┐
│ Node 1 │    │ Node 2 │    │ Node 3 │
│ Chrome │    │Firefox │    │ Edge   │
│Windows │    │ Linux  │    │ macOS  │
└────────┘    └────────┘    └────────┘
```

## 📦 Prerequisites

- **Java JDK** 11 or higher
- **Maven** 3.6+
- **Docker** and **Docker Compose** (for Grid setup)
- **Git** (for version control)

## 🚀 Selenium Grid Setup

### Option 1: Standalone Grid (Quick Start)

```bash
# Download Selenium Grid JAR
wget https://github.com/SeleniumHQ/selenium/releases/download/selenium-4.15.0/selenium-server-4.15.0.jar

# Start standalone mode (Hub + Node in one)
java -jar selenium-server-4.15.0.jar standalone

# Grid will be available at: http://localhost:4444
```

### Option 2: Hub and Nodes (Traditional)

#### Start Hub

```bash
java -jar selenium-server-4.15.0.jar hub
```

Hub will run on: `http://localhost:4444`

#### Start Chrome Node

```bash
java -jar selenium-server-4.15.0.jar node \
  --hub http://localhost:4444 \
  --driver-implementation chrome
```

#### Start Firefox Node

```bash
java -jar selenium-server-4.15.0.jar node \
  --hub http://localhost:4444 \
  --driver-implementation firefox
```

#### Start Edge Node

```bash
java -jar selenium-server-4.15.0.jar node \
  --hub http://localhost:4444 \
  --driver-implementation edge
```

### Option 3: Docker Compose (Recommended)

Create `docker-compose.yml`:

```yaml
version: "3"
services:
  selenium-hub:
    image: selenium/hub:4.15.0
    container_name: selenium-hub
    ports:
      - "4444:4444"
      - "4442:4442"
      - "4443:4443"
    environment:
      - SE_SESSION_REQUEST_TIMEOUT=300
      - SE_SESSION_RETRY_INTERVAL=5
      - SE_NODE_MAX_SESSIONS=5

  chrome:
    image: selenium/node-chrome:4.15.0
    container_name: chrome-node
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
      - SE_NODE_MAX_SESSIONS=3
    ports:
      - "5900:5900"

  firefox:
    image: selenium/node-firefox:4.15.0
    container_name: firefox-node
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
      - SE_NODE_MAX_SESSIONS=3
    ports:
      - "5901:5900"

  edge:
    image: selenium/node-edge:4.15.0
    container_name: edge-node
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
      - SE_NODE_MAX_SESSIONS=3
    ports:
      - "5902:5900"
```

#### Start Grid with Docker Compose

```bash
# Start Grid
docker-compose up -d

# Check Grid status
docker-compose ps

# View Grid Console
open http://localhost:4444

# Stop Grid
docker-compose down
```

### Option 4: Kubernetes (Enterprise)

For production-grade Grid deployment with auto-scaling.

```bash
# Install using Helm
helm repo add selenium https://www.selenium.dev/docker-selenium
helm install selenium-grid selenium/selenium-grid
```

## 🔧 Framework Configuration

### Configuration.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- Selenium Grid Configuration -->
    <grid>
        <enabled>true</enabled>
        <hubUrl>http://localhost:4444/wd/hub</hubUrl>
        <remoteExecution>true</remoteExecution>
    </grid>
    
    <!-- Browser Configuration -->
    <browsers>
        <browser>
            <name>chrome</name>
            <version>latest</version>
            <platform>LINUX</platform>
            <headless>false</headless>
        </browser>
        <browser>
            <name>firefox</name>
            <version>latest</version>
            <platform>LINUX</platform>
            <headless>false</headless>
        </browser>
        <browser>
            <name>edge</name>
            <version>latest</version>
            <platform>WINDOWS</platform>
            <headless>false</headless>
        </browser>
    </browsers>
    
    <!-- Environment Configuration -->
    <environment>
        <baseUrl>https://example.com</baseUrl>
        <timeout>30</timeout>
        <implicitWait>10</implicitWait>
        <explicitWait>30</explicitWait>
        <pageLoadTimeout>60</pageLoadTimeout>
    </environment>
    
    <!-- Parallel Execution -->
    <execution>
        <parallel>true</parallel>
        <threadCount>5</threadCount>
        <maxRetries>2</maxRetries>
    </execution>
    
    <!-- Reporting -->
    <reporting>
        <screenshotOnFailure>true</screenshotOnFailure>
        <reportDirectory>Reports</reportDirectory>
        <videoRecording>false</videoRecording>
    </reporting>
</configuration>
```

### TestData.json

```json
{
  "gridConfiguration": {
    "hubUrl": "http://localhost:4444/wd/hub",
    "browsers": ["chrome", "firefox", "edge"],
    "platforms": ["LINUX", "WINDOWS"],
    "maxSessions": 5,
    "timeout": 300
  },
  "environment": {
    "baseUrl": "https://example.com",
    "timeout": 30
  },
  "users": {
    "validUser": {
      "username": "testuser@example.com",
      "password": "Test@123"
    }
  }
}
```

## 💻 Grid Manager Implementation

### GridManager.java

```java
package common;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.openqa.selenium.firefox.FirefoxOptions;
import org.openqa.selenium.edge.EdgeOptions;
import org.openqa.selenium.remote.RemoteWebDriver;
import org.openqa.selenium.Platform;
import java.net.URL;
import java.net.MalformedURLException;
import java.time.Duration;

public class GridManager {
    
    private static ThreadLocal<WebDriver> driver = new ThreadLocal<>();
    private static final String GRID_URL = "http://localhost:4444/wd/hub";
    
    /**
     * Initialize RemoteWebDriver for Selenium Grid
     */
    public static void initializeGridDriver(String browser, String platform) {
        try {
            URL hubUrl = new URL(GRID_URL);
            
            switch (browser.toLowerCase()) {
                case "chrome":
                    ChromeOptions chromeOptions = new ChromeOptions();
                    chromeOptions.setPlatformName(platform);
                    chromeOptions.addArguments("--start-maximized");
                    chromeOptions.addArguments("--disable-notifications");
                    driver.set(new RemoteWebDriver(hubUrl, chromeOptions));
                    break;
                    
                case "firefox":
                    FirefoxOptions firefoxOptions = new FirefoxOptions();
                    firefoxOptions.setPlatformName(platform);
                    driver.set(new RemoteWebDriver(hubUrl, firefoxOptions));
                    break;
                    
                case "edge":
                    EdgeOptions edgeOptions = new EdgeOptions();
                    edgeOptions.setPlatformName(platform);
                    driver.set(new RemoteWebDriver(hubUrl, edgeOptions));
                    break;
                    
                default:
                    throw new IllegalArgumentException("Browser not supported: " + browser);
            }
            
            driver.get().manage().window().maximize();
            driver.get().manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
            driver.get().manage().timeouts().pageLoadTimeout(Duration.ofSeconds(60));
            
            System.out.println("Driver initialized on Grid: " + browser + " - " + platform);
            
        } catch (MalformedURLException e) {
            throw new RuntimeException("Invalid Grid Hub URL: " + GRID_URL, e);
        }
    }
    
    /**
     * Get current WebDriver instance
     */
    public static WebDriver getDriver() {
        return driver.get();
    }
    
    /**
     * Quit WebDriver and remove from ThreadLocal
     */
    public static void quitDriver() {
        if (driver.get() != null) {
            driver.get().quit();
            driver.remove();
            System.out.println("Driver quit successfully");
        }
    }
    
    /**
     * Check if Grid is available
     */
    public static boolean isGridAvailable() {
        try {
            URL statusUrl = new URL(GRID_URL + "/status");
            statusUrl.openConnection().connect();
            return true;
        } catch (Exception e) {
            System.err.println("Grid is not available: " + e.getMessage());
            return false;
        }
    }
}
```

## 🧪 Running Tests on Grid

### Run All Tests on Grid

```bash
# Ensure Grid is running first
docker-compose up -d

# Run tests
mvn clean test -Dgrid.enabled=true
```

### Run Tests on Specific Browser

```bash
# Chrome on Grid
mvn test -Dbrowser=chrome -Dgrid.enabled=true

# Firefox on Grid
mvn test -Dbrowser=firefox -Dgrid.enabled=true

# Edge on Grid
mvn test -Dbrowser=edge -Dgrid.enabled=true
```

### Run Tests in Parallel on Grid

```bash
mvn test -Dgrid.enabled=true -Dparallel=true -DthreadCount=5
```

### Run with Tags on Grid

```bash
# Smoke tests on Grid
mvn test -Dcucumber.filter.tags="@smoke" -Dgrid.enabled=true

# Regression on multiple browsers
mvn test -Dcucumber.filter.tags="@regression" -Dgrid.enabled=true -Dparallel=true
```

### Run on Specific Platform

```bash
mvn test -Dbrowser=chrome -Dplatform=LINUX -Dgrid.enabled=true
mvn test -Dbrowser=edge -Dplatform=WINDOWS -Dgrid.enabled=true
```

## 🏃 Test Runner for Grid

### GridRunner.java

```java
package runner;

import io.cucumber.junit.Cucumber;
import io.cucumber.junit.CucumberOptions;
import org.junit.runner.RunWith;

@RunWith(Cucumber.class)
@CucumberOptions(
    features = "src/test/java/features",
    glue = {"stepdefinitions"},
    plugin = {
        "pretty",
        "html:Reports/html-reports/cucumber.html",
        "json:Reports/json-reports/cucumber.json",
        "junit:Reports/xml-reports/cucumber.xml",
        "timeline:Reports/timeline"
    },
    monochrome = true,
    tags = "@regression",
    dryRun = false
)
public class GridRunner {
    // Cucumber will use this class to run tests on Grid
}
```

### Hooks.java for Grid

```java
package stepdefinitions;

import io.cucumber.java.*;
import common.GridManager;
import common.ConfigReader;
import common.ScreenshotUtil;

public class Hooks {
    
    @Before
    public void beforeScenario(Scenario scenario) {
        String browser = System.getProperty("browser", "chrome");
        String platform = System.getProperty("platform", "LINUX");
        boolean gridEnabled = Boolean.parseBoolean(
            System.getProperty("grid.enabled", "true")
        );
        
        System.out.println("=".repeat(60));
        System.out.println("Starting Scenario: " + scenario.getName());
        System.out.println("Browser: " + browser + " | Platform: " + platform);
        System.out.println("Grid Enabled: " + gridEnabled);
        System.out.println("=".repeat(60));
        
        if (gridEnabled) {
            // Check if Grid is available
            if (!GridManager.isGridAvailable()) {
                throw new RuntimeException("Selenium Grid is not available!");
            }
            GridManager.initializeGridDriver(browser, platform);
        } else {
            // Use local driver
            LocalDriverManager.initializeDriver(browser);
        }
    }
    
    @After
    public void afterScenario(Scenario scenario) {
        if (scenario.isFailed()) {
            // Take screenshot on failure
            byte[] screenshot = ScreenshotUtil.takeScreenshot();
            scenario.attach(screenshot, "image/png", scenario.getName());
        }
        
        GridManager.quitDriver();
        System.out.println("Scenario completed: " + scenario.getName());
    }
    
    @AfterStep
    public void afterStep(Scenario scenario) {
        // Optional: Take screenshot after each step
        if (scenario.isFailed()) {
            byte[] screenshot = ScreenshotUtil.takeScreenshot();
            scenario.attach(screenshot, "image/png", "Failed Step");
        }
    }
}
```

## 📊 Monitoring Grid

### Grid Console

Access the Grid console to monitor test execution:

```
http://localhost:4444/ui
```

Features:
- View active sessions
- See available nodes
- Monitor browser instances
- Check session queue
- View node capabilities

### Grid Status API

Check Grid status programmatically:

```bash
# Get Grid status
curl http://localhost:4444/status

# Get sessions info
curl http://localhost:4444/wd/hub/sessions
```

### Docker Logs

Monitor Grid logs:

```bash
# View hub logs
docker logs selenium-hub -f

# View Chrome node logs
docker logs chrome-node -f

# View all logs
docker-compose logs -f
```

## 🔄 Advanced Grid Configuration

### Scale Grid Nodes

```bash
# Scale Chrome nodes to 3 instances
docker-compose up -d --scale chrome=3

# Scale Firefox nodes to 2 instances
docker-compose up -d --scale firefox=2

# Scale multiple browsers
docker-compose up -d --scale chrome=3 --scale firefox=2 --scale edge=2
```

### Custom Node Configuration

Create `node-config.json`:

```json
{
  "capabilities": [
    {
      "browserName": "chrome",
      "maxInstances": 5,
      "seleniumProtocol": "WebDriver",
      "platformName": "LINUX"
    }
  ],
  "proxy": "org.openqa.grid.selenium.proxy.DefaultRemoteProxy",
  "maxSession": 5,
  "port": 5555,
  "register": true,
  "registerCycle": 5000,
  "hub": "http://localhost:4444"
}
```

Start node with config:

```bash
java -jar selenium-server-4.15.0.jar node --config node-config.json
```

## 🎯 Parallel Execution with TestNG

### testng.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="Selenium Grid Test Suite" parallel="tests" thread-count="5">
    
    <test name="Chrome Tests" parallel="false">
        <parameter name="browser" value="chrome"/>
        <parameter name="platform" value="LINUX"/>
        <classes>
            <class name="runner.GridRunner"/>
        </classes>
    </test>
    
    <test name="Firefox Tests" parallel="false">
        <parameter name="browser" value="firefox"/>
        <parameter name="platform" value="LINUX"/>
        <classes>
            <class name="runner.GridRunner"/>
        </classes>
    </test>
    
    <test name="Edge Tests" parallel="false">
        <parameter name="browser" value="edge"/>
        <parameter name="platform" value="WINDOWS"/>
        <classes>
            <class name="runner.GridRunner"/>
        </classes>
    </test>
    
</suite>
```

Run with TestNG:

```bash
mvn test -DsuiteXmlFile=testng.xml
```

## 🐳 Complete Docker Setup

### Dockerfile

```dockerfile
FROM maven:3.8-openjdk-11

WORKDIR /app

# Copy dependencies
COPY pom.xml .
RUN mvn dependency:go-offline

# Copy source code
COPY src ./src
COPY Configuration.xml .
COPY ObjectRepository.json .
COPY TestData.json .

# Wait for Grid to be ready
COPY wait-for-grid.sh .
RUN chmod +x wait-for-grid.sh

# Run tests
CMD ["./wait-for-grid.sh", "mvn", "clean", "test", "-Dgrid.enabled=true"]
```

### wait-for-grid.sh

```bash
#!/bin/bash
set -e

GRID_URL="http://selenium-hub:4444/wd/hub/status"
TIMEOUT=60
ELAPSED=0

echo "Waiting for Selenium Grid to be ready..."

until $(curl --output /dev/null --silent --head --fail $GRID_URL); do
    if [ $ELAPSED -ge $TIMEOUT ]; then
        echo "Timeout waiting for Grid"
        exit 1
    fi
    
    echo "Grid not ready yet, waiting... ($ELAPSED/$TIMEOUT)"
    sleep 5
    ELAPSED=$((ELAPSED + 5))
done

echo "Selenium Grid is ready!"
exec "$@"
```

### docker-compose-full.yml

```yaml
version: "3"
services:
  selenium-hub:
    image: selenium/hub:4.15.0
    container_name: selenium-hub
    ports:
      - "4444:4444"
    networks:
      - grid

  chrome:
    image: selenium/node-chrome:4.15.0
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
    networks:
      - grid

  firefox:
    image: selenium/node-firefox:4.15.0
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
    networks:
      - grid

  tests:
    build: .
    depends_on:
      - selenium-hub
      - chrome
      - firefox
    environment:
      - GRID_URL=http://selenium-hub:4444/wd/hub
    volumes:
      - ./Reports:/app/Reports
    networks:
      - grid

networks:
  grid:
```

Run complete setup:

```bash
docker-compose -f docker-compose-full.yml up --abort-on-container-exit
```

## 📈 Performance Optimization

### Grid Performance Tips

1. **Increase Max Sessions**
   ```yaml
   environment:
     - SE_NODE_MAX_SESSIONS=5
   ```

2. **Increase Shared Memory**
   ```yaml
   shm_size: 2gb
   ```

3. **Use Session Timeout**
   ```yaml
   environment:
     - SE_SESSION_REQUEST_TIMEOUT=300
   ```

4. **Scale Nodes Based on Load**
   ```bash
   docker-compose up -d --scale chrome=5
   ```

## 🔐 Security Best Practices

1. **Use Authentication** (Grid 4)
   ```bash
   java -jar selenium-server.jar hub --username admin --password secret
   ```

2. **Enable HTTPS**
3. **Restrict Network Access**
4. **Use Firewall Rules**
5. **Regular Security Updates**

## 📚 Maven Dependencies

```xml
<dependencies>
    <!-- Selenium -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.15.0</version>
    </dependency>
    
    <!-- Selenium Grid -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-grid</artifactId>
        <version>4.15.0</version>
    </dependency>
    
    <!-- Cucumber -->
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>7.14.0</version>
    </dependency>
    
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-junit</artifactId>
        <version>7.14.0</version>
    </dependency>
    
    <!-- TestNG (if using) -->
    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.8.0</version>
    </dependency>
</dependencies>
```

## 🐛 Troubleshooting

### Grid Not Starting

```bash
# Check if ports are available
netstat -an | grep 4444

# Check Docker containers
docker ps -a

# View logs
docker logs selenium-hub
```

### Tests Not Connecting to Grid

```bash
# Verify Grid URL
curl http://localhost:4444/wd/hub/status

# Check network connectivity
ping localhost

# Verify browser nodes are registered
open http://localhost:4444/ui
```

### Node Not Registering

```bash
# Check node logs
docker logs chrome-node

# Verify event bus configuration
# Check SE_EVENT_BUS_HOST environment variable
```

## 📖 Resources

- **Selenium Grid Documentation**: https://www.selenium.dev/documentation/grid/
- **Docker Selenium**: https://github.com/SeleniumHQ/docker-selenium
- **Cucumber Documentation**: https://cucumber.io/docs/cucumber/

## 👥 Contributors

- **Your Name** - Grid setup and framework development

---

**Last Updated**: February 2026
**Selenium Grid Version**: 4.15.0
**Framework Version**: 1.0.0

## 🎯 Quick Start Commands

```bash
# 1. Start Grid
docker-compose up -d

# 2. Verify Grid
open http://localhost:4444

# 3. Run tests
mvn clean test -Dgrid.enabled=true

# 4. View reports
open Reports/html-reports/cucumber.html

# 5. Stop Grid
docker-compose down
```
