# CVE Analyzer

Automates processing of CVE tickets in Freshservice by extracting CVE details, searching Notion for affected customer environments, and delivering actionable summaries with remediation steps and impact notifications.

## Table of Contents

- [About The Project](#about-the-project)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## About The Project

CVE Analyzer streamlines the handling of CVE tickets by:
- Extracting CVE data, score, and remediation info from links from Freshservice tickets
- Searching Notion for affected customer environments using key terms
- Generating summaries and sending team notifications with impact, remediation steps, and reference links

This tool is designed for security teams and IT support staff who need to quickly assess and respond to vulnerabilities affecting their clients.

---

## Getting Started

### Prerequisites

- Freshservice account with Workflow Automator access
- Notion API key and database ID
- OpenAI/Claude API key (for CVE analysis)
- Access to internal client environment database
- Git installed locally

### Installation

1. Clone the repository:git clone https://github.com/your-username/cveanalyzer.git
cd cveanalyzer

2. Install dependencies (if any):
npm install

or
pip install -r requirements.txt

3. Configure environment variables:
cp .env.example .env

Update with your API keys and database connection string

4. Set up Freshservice Workflow Automator:
- Create a new workflow triggered by "Ticket is Raised"
- Condition: Subject or Description contains "CVE"
- Action: Trigger webhook to your bot endpoint

---

## Usage

1. When a CVE ticket is created in Freshservice, the bot:
- Extracts CVE data, score, and remediation info
- Searches Notion for affected customer environments
- Generates a summary and sends a notification to your team

2. Example notification:
- CVE: CVE-2023-1234
- Score: 8.1 (High)
- Affected Customers: Client A, Client B
- Remediation Steps:
  1. Update hardware to latest stable patch
  2. [whatever remediation steps are found in the CVEs]
  3. If none, say no redmediation steps exists at this time.
- Reference: [CVE reference link]

---

## Contributing

Contributions are welcome! Please open an issue or pull request for any changes.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

---

## Contact

Kayla Nguyen - knguyen@wholestacksolutions.com

Project Link: https://github.com/knguyen-ulu/cveanalyzer/

---

