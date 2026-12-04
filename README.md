# 💻Zscan

**Zscan** is a Python-based web security scanner designed to identify potential security issues and collect useful information about a target web application.

It combines multiple security inspection modules into a single scanning workflow and generates structured reports with severity and confidence levels.

<img width="817" height="389" alt="image" src="https://github.com/user-attachments/assets/dc718fe1-ebf8-4396-b96e-5addad65c086" />



## 💉Features

- **TCP Port Scanning** — Checks a predefined list of commonly used TCP ports.
- **TLS Inspection** — Inspects TLS versions, cipher suites, and certificate information.
- **Security Header Analysis** — Checks for missing security headers and potential configuration weaknesses.
- **Technology Fingerprinting** — Identifies web technologies and frameworks using HTTP headers and page content.
- **Directory and File Discovery** — Checks predefined paths and evaluates responses against a baseline 404 page.
- **Robots.txt and Sitemap Analysis** — Inspects common discovery files and extracts relevant information.
- **JavaScript Analysis** — Extracts potential API endpoints and detects possible exposed secrets.
- **Vulnerability Checks** — Performs selected checks for issues such as reflected input, CORS misconfiguration, and unsafe HTTP behavior.
- **JSON Reporting** — Saves scan results in a structured JSON format.

## 👾Reporting

Zscan organizes findings using:

- **Severity:** Critical, High, Medium, Low, and Informational
- **Confidence:** Confirmed, Likely, and Possible
- **Evidence:** Relevant response details and supporting information
- **Target Information:** URLs, detected technologies, open ports, and TLS details

These classifications help make results easier to review and prioritize.

## 🤖Performance and Compatibility

- Asynchronous request handling with `asyncio`
- Configurable concurrency levels through scan profiles
- Request timeouts and randomized delays
- Optional `aiohttp` support for asynchronous HTTP requests
- Optional `rich` support for enhanced terminal output
- Standard-library fallback when optional dependencies are unavailable

## 🔑Requirements

- Python 3
- `aiohttp` (optional, recommended for asynchronous performance)
- `rich` (optional, for enhanced terminal output)

Install optional dependencies:

```bash
pip install aiohttp rich
```

## 💎Responsible Use

Zscan is intended for authorized security testing, defensive assessments, and educational purposes.

Only scan systems that you own or have explicit permission to assess. Unauthorized scanning may violate applicable laws, policies, or terms of service.

The scanner provides automated indicators, not a guarantee that a vulnerability exists. Always review findings and validate results within an authorized testing environment.

## 📜License

This project is licensed under the **Apache License 2.0**.

See the [LICENSE](LICENSE) file for details.

---

**Developed by D34THW4RN**
