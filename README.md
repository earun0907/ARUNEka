# HTTPBin Post API Performance Test Suite (JMeter + Docker Compose)

## Overview
This suite tests the first post HTTPBin API:

## Setup

### 1️⃣ Run via Docker Compose (Recommended)

 Prerequisites
- Docker installed and running
- Project folder structured like this:

This will:
- Launch the JMeter container
- Execute the test plan in non-GUI mode
- Save results to jmeter/results/results.jtl
📊 View Results
- Open results.jtl in JMeter GUI for visual analysis
- Or convert to CSV and import into Power BI or Excel for custom dashboards
🧹 Clean Up
docker-compose down

### 2️⃣ Run JMeter GUI (Optional)

- Java 8 or higher installed
•	Apache JMeter downloaded from https://jmeter.apache.org/download_jmeter.cgi

## Results & Reports

After running the test via Docker Compose, results are saved to:
httpbin-jmeter-suite/jmeter/results/results.jtl

📈 How to Analyze the Results
🧪 Option 1: JMeter GUI
- Open JMeter GUI
- Go to File → Open and load your test-plan.jmx
- Add a listener (e.g., Aggregate Report, View Results Tree, or Summary Report)
- Load the .jtl file via the listener to visualize:
- Average response time
- Min/Max response time
- Throughput (requests/sec)
- Error % and response codes
- Latency and percentiles (90%, 95%, 99%)

📊 Option 2: Convert to CSV for Power BI / Excel
- Open results.jtl in a text editor or Excel
- Save as .csv if needed
- Import into Power BI or Excel
- Create dashboards to visualize:
- Response time trends over time
- Error distribution
- Load vs. performance correlation

  # Tool Choosen
 - Jmeter - This is open source and suitable for all kind of performance testing

# Approach:

# Requirement Analysis:

Reviewed NFRs (Non-Functional Requirements) such as expected user load, peak load, response time SLAs, and system architecture.

