# 🔍 Security Lens

### Advanced VAPT Reconnaissance & CVSS Scoring Suite

**Turn your browser into a powerful security reconnaissance engine.**

Security Lens is an advanced Chrome extension designed for penetration testers, bug bounty hunters, and cybersecurity professionals. It performs targeted Vulnerability Assessment and Penetration Testing (VAPT) checks against active web applications, helping identify potential security weaknesses with technical evidence, Proofs of Concepts (PoCs), and automated CVSS v3.1 scoring.

From Broken Link Hijacking and JavaScript secret detection to CORS misconfigurations and clickjacking verification, Security Lens streamlines the reconnaissance and manual security testing workflow.

\<p align="center">
&#x20; \<a href="[https://chromewebstore.google.com/detail/security-lens/facogfgpfagdjfljaikelikmcpnpmmnl](https://chromewebstore.google.com/detail/security-lens/facogfgpfagdjfljaikelikmcpnpmmnl)">
&#x20;   \<strong>Install Security Lens from Chrome Web Store\</strong>
&#x20; \</a>
\</p>

---

## 🚀 Key Features

Security Lens includes **7 targeted security assessment modules** to help security professionals identify common web application vulnerabilities and information disclosures.

### 1. Broken Link Hijacking (BLH) Engine

- Extracts external URLs from HTML anchors, scripts, and iframes.
- Identifies potentially expired external domains using DNS resolution.
- Detects broken links and HTTP 404 responses.
- Filters temporary 5xx server errors to reduce false positives.

### 2. JavaScript Static Analyzer (SAST)

- Analyzes JavaScript files and external bundles.
- Identifies potentially exposed API keys and hardcoded secrets.
- Detects sensitive patterns associated with AWS, Stripe, OpenAI, and JWTs.
- Extracts hidden API endpoints and internal routes.
- Identifies potentially dangerous DOM-based XSS sinks, including `innerHTML` and `eval`.

### 3. Active CORS Misconfiguration Scanner

- Tests Cross-Origin Resource Sharing (CORS) configurations.
- Analyzes manipulated Origin header behavior.
- Identifies potentially dangerous wildcard origin policies.
- Checks for null-origin trust configurations.
- Helps validate potential cross-origin data exposure.

### 4. Clickjacking Verifier & PoC

- Evaluates `X-Frame-Options` security headers.
- Analyzes CSP `frame-ancestors` policies.
- Identifies potentially vulnerable framing configurations.
- Includes an interactive Overlay Test to visually verify frameability.

### 5. Internal IP & Path Disclosure

- Scans DOM content and JSON responses for internal IP addresses.
- Identifies potential exposure of private network ranges.
- Detects disclosed Windows and Unix filesystem paths.
- Handles double-escaped filesystem path patterns.

### 6. Banner Grabbing & WAF Detection

- Analyzes HTTP response headers.
- Fingerprints web server technologies.
- Inspects error response bodies for identifying signatures.
- Detects common Web Application Firewalls (WAFs), including Cloudflare and Akamai.

### 7. Security Header Assessment

- Audits HTTP security headers.
- Identifies missing or weak security configurations.
- Checks for:
  - HTTP Strict Transport Security (HSTS)
  - Content Security Policy (CSP)
  - X-Content-Type-Options
  - X-Frame-Options
  - Referrer-Policy
- Highlights potential improvements to the application's security posture.

---

## 📊 Professional Reporting & Export

Security Lens transforms scan results into structured security findings suitable for penetration testing workflows.

| Reporting Feature     | Description                                                          |
| --------------------- | -------------------------------------------------------------------- |
| Executive PDF Summary | Generates a clean, one-page security overview.                       |
| CVSS v3.1 Scoring     | Provides automated vulnerability severity and risk metrics.          |
| JSON Export           | Exports structured vulnerability findings and technical evidence.    |
| Text Export           | Generates readable technical reports.                                |
| HTTP Evidence         | Includes relevant raw HTTP request headers and response information. |
| CVSS Vector Strings   | Provides scoring vectors for vulnerability assessment workflows.     |

**Designed for professional security assessments, vulnerability validation, and bug bounty reporting.**

---

## 🛠️ Installation

### Option 1: Chrome Web Store

The easiest way to get started:

1. Visit the [Security Lens Chrome Web Store](https://chromewebstore.google.com/detail/security-lens/facogfgpfagdjfljaikelikmcpnpmmnl).
2. Click **Add to Chrome**.
3. Pin the extension to your browser toolbar.
4. Navigate to your authorized testing target.
5. Open Security Lens and initiate your assessment.

### Option 2: Install from Source

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/security-lens.git
   ```

2. Open Google Chrome and navigate to:

   ```text
   chrome://extensions/
   ```

3. Enable **Developer mode**.

4. Click **Load unpacked**.

5. Select the cloned project directory.

6. Pin Security Lens to your browser toolbar.

> Replace `YOUR_USERNAME/security-lens` with your actual GitHub repository URL.

---

## 💻 How It Works

1. **Navigate:** Open the web application you want to assess.
2. **Launch:** Click the Security Lens extension icon.
3. **Scan:** Execute the available VAPT reconnaissance modules.
4. **Analyze:** Review detected issues, technical evidence, and CVSS v3.1 scores.
5. **Validate:** Manually verify findings and use available PoCs.
6. **Export:** Generate PDF, JSON, or text reports for documentation.

---

## 🔐 Privacy & Security

Security Lens is designed with a privacy-first approach.

- All scanning and analysis are performed locally within the browser.
- No browsing history is collected or tracked.
- No target URLs or vulnerability findings are transmitted to external servers by the extension.
- No external analytics or tracking of security assessment activity.

Your targets. Your findings. Your control.

---

## 🎯 Who Is It For?

- **Penetration Testers:** Accelerate web application security assessments.
- **Bug Bounty Hunters:** Streamline reconnaissance and identify potential vulnerabilities.
- **Security Researchers:** Investigate common web security weaknesses.
- **Application Security Engineers:** Assess application security configurations.
- **Cybersecurity Students:** Learn and practice practical web security testing.

---

## 🧰 Technology & Security Standards

Security Lens focuses on practical web application security testing and vulnerability assessment workflows.

- OWASP Web Security concepts
- CVSS v3.1 vulnerability scoring
- JavaScript Static Analysis (SAST)
- HTTP Security Headers
- Cross-Origin Resource Sharing (CORS)
- Content Security Policy (CSP)
- DOM-based XSS detection patterns

---

## ⚠️ Disclaimer

Security Lens is intended strictly for authorized security testing, educational purposes, and legitimate security research.

- Only scan websites and applications for which you have explicit authorization.
- Do not use the extension to access, extract, or manipulate unauthorized information.
- Automated findings should always be manually validated before reporting.
- Detected patterns do not necessarily represent exploitable vulnerabilities.

The author is not responsible for misuse, unauthorized testing, or damages resulting from the use of this tool.

---

## 👨‍💻 Author

**Pratham Verma**

Cybersecurity Engineer | Penetration Tester | Security Researcher

- Portfolio: [prathamverma.vercel.app](https://prathamverma.vercel.app/)
- GitHub: [Pratham-verma](https://github.com/Pratham-verma)
- Chrome Extension: [Security Lens](https://chromewebstore.google.com/detail/security-lens/facogfgpfagdjfljaikelikmcpnpmmnl)

---

## 📌 Project Information

| Details  | Information          |
| -------- | -------------------- |
| Project  | Security Lens        |
| Version  | 1.1.0                |
| Category | Cybersecurity / VAPT |
| Platform | Google Chrome        |
| Type     | Browser Extension    |
| Scoring  | CVSS v3.1            |
| Author   | Pratham Verma        |

---

\<p align="center">   \<strong>Security Lens — Recon. Analyze. Validate. Secure.\</strong>   \<br/>   Built for the cybersecurity community. \</p>
