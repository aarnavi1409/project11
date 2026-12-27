# RepoSentry — Complete Source Listing

This document contains the complete contents of every project file, with paths relative to the `reposentry/` root.

## `.env.example`

````bash
# Optional GitHub personal access token for higher API rate limits.
# Never commit a real token. Public unauthenticated requests also work.
GITHUB_TOKEN=
PORT=3000
````

## `.github/ISSUE_TEMPLATE/bug_report.yml`

````yaml
name: Bug report
description: Report a reproducible problem in RepoSentry.
title: "bug: "
labels: ["bug", "triage"]
body:
  - type: textarea
    id: summary
    attributes:
      label: What happened?
      description: Describe the issue clearly.
    validations:
      required: true
  - type: textarea
    id: reproduce
    attributes:
      label: Steps to reproduce
      description: Include the repository URL only if it is public and safe to share.
    validations:
      required: true
  - type: input
    id: environment
    attributes:
      label: Node.js version and operating system
    validations:
      required: true
````

## `.github/workflows/ci.yml`

````yaml
name: CI

on:
  push:
  pull_request:

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
      - name: Install dependencies
        run: npm install
      - name: Run ESLint
        run: npm run lint
      - name: Run tests
        run: npm test
````

## `.gitignore`

````text
node_modules/
dist/
.env
.env.*
!.env.example
.DS_Store
coverage/
*.log
npm-debug.log*
````

## `.prettierrc.json`

````text
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "printWidth": 100
}
````

## `CODE_OF_CONDUCT.md`

````markdown
# Contributor Covenant Code of Conduct

## Our pledge
We are committed to providing a welcoming and respectful environment for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

## Our standards
Examples of behavior that contributes to a positive environment include:
- Showing empathy and kindness.
- Respecting differing opinions and experiences.
- Giving and accepting constructive feedback gracefully.
- Taking responsibility and learning from mistakes.

Unacceptable behavior includes harassment, insults, personal attacks, discrimination, and publishing another person's private information without permission.

## Enforcement
Project maintainers are responsible for clarifying and enforcing these standards. Report unacceptable behavior privately to the maintainers listed in the repository. Reports will be reviewed fairly and confidentially.

This code of conduct is adapted from the Contributor Covenant, version 2.1 (https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
````

## `CONTRIBUTING.md`

````markdown
# Contributing to RepoSentry

Thanks for considering a contribution. Small, focused pull requests are welcome.

## Before you start
- Check existing issues and pull requests to avoid duplicated work.
- For significant changes, open an issue first to discuss the proposal.
- Never include credentials, private repository contents, or personal access tokens in issues or tests.

## Local setup
1. Install Node.js 20 or newer.
2. Fork and clone the repository.
3. Run `npm install`.
4. Run `npm test` and `npm run lint` before making changes.
5. Start the app with `npm start`.

## Pull request checklist
- Explain the problem and the approach.
- Add or update tests for behavior changes.
- Keep functions focused and use descriptive names.
- Preserve accessibility and responsive behavior.
- Run `npm test`, `npm run lint`, and `npm run format`.
- Update documentation when behavior or setup changes.

By submitting a contribution, you agree that it may be distributed under the project's MIT license.
````

## `LICENSE`

````text
MIT License

Copyright (c) 2026 RepoSentry contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
````

## `README.md`

````markdown
# RepoSentry

> An intelligent GitHub repository analyzer that detects documentation gaps and repository hygiene issues, then generates actionable improvement reports.

![RepoSentry dashboard screenshot placeholder](docs/screenshots/dashboard-placeholder.svg)

## Why RepoSentry?

A repository can contain working code and still be difficult to understand, use, or maintain. Missing setup instructions, absent contribution guidance, and unclear project metadata create friction for visitors and collaborators. RepoSentry gives maintainers a quick, transparent checklist of common repository quality signals.

## Features

- Analyze public GitHub repositories by URL.
- Inspect repository metadata, root-level files, and README content.
- Check for README, license, contribution guide, code of conduct, and `.gitignore`.
- Assess README title, detail, structure, installation guidance, and usage examples.
- Detect broken relative Markdown links against the inspected repository root tree.
- Extract external Markdown links for follow-up review.
- Calculate a transparent 0–100 score based on passing checks.
- Generate prioritized, actionable recommendations.
- Export the complete report as JSON.
- Responsive, keyboard-accessible dashboard.
- No runtime npm dependencies; read-only access to public repositories.

## Requirements

- Node.js 20 or newer.
- npm.
- Internet access to reach the GitHub REST API.

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/reposentry.git
cd reposentry
npm install
npm start
```

Open <http://localhost:3000>.

A GitHub token is optional for public repositories. If you configure one, set `GITHUB_TOKEN` in your local environment or `.env` using your own environment loader. The application intentionally does not load `.env` files automatically, so export the variable in your shell or use a process manager that injects environment variables. Never commit tokens.

```bash
# macOS / Linux
export GITHUB_TOKEN="your-token"
npm start

# PowerShell
$env:GITHUB_TOKEN="your-token"
npm start
```

## Usage

1. Start the server with `npm start`.
2. Paste a public repository URL, for example `https://github.com/nodejs/node`.
3. Select **Analyze repository**.
4. Review the score, checks, recommendations, and root structure.
5. Select **Export JSON** to save the report.

### API

`POST /api/analyze`

Request:

```json
{ "repositoryUrl": "https://github.com/nodejs/node" }
```

Response: a JSON report with `repository`, `score`, `checks`, `recommendations`, `readme`, `structure`, and `limitations` fields.

`GET /api/health` returns a lightweight service health response.

## Screenshots

Replace the placeholder above with a screenshot of the running dashboard. Suggested location: `docs/screenshots/dashboard.png`.

A future animated walkthrough can be added as `docs/screenshots/demo.gif`.

## Scoring methodology

The first version uses a simple, explainable score: each of the 14 checks has equal weight. The score is the rounded percentage of checks that pass. It is a documentation and repository-hygiene indicator, not a security audit, code-quality guarantee, or judgment of project value.

## Scope and limitations

- Only the repository root tree and README are inspected.
- External Markdown links are extracted but not fetched; live external link availability is not confirmed. Relative links are checked only against the inspected root tree.
- Private repositories are not supported by the user interface in this release.
- GitHub API rate limits apply. An optional token can increase the available quota.
- The analyzer does not execute repository code or modify repositories.

## Development

```bash
npm install
npm run dev
npm test
npm run lint
npm run format
npm run build
# Optional production-style run from the generated build
cd dist && npm start
```

## Project structure

```text
reposentry/
├── .github/                 # CI and issue templates
├── docs/                    # Documentation and screenshots
├── examples/                # API request examples
├── scripts/                 # Build helper
├── src/
│   ├── analyzer/             # Pure analysis and validation logic
│   ├── public/               # Browser UI
│   └── server/               # HTTP server and GitHub API client
├── tests/                    # Node test runner tests
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
├── package.json
└── README.md
```

## Roadmap

- [ ] Optional live HTTP link verification with safe URL restrictions.
- [ ] Nested directory and source-language insights.
- [ ] Compare reports over time.
- [ ] Optional GitHub Actions integration.
- [ ] Configurable scoring profiles.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), follow the [Code of Conduct](CODE_OF_CONDUCT.md), and open an issue for larger changes before submitting a pull request.

## License

MIT. See [LICENSE](LICENSE).
````

## `docs/SCORING.md`

````markdown
# Scoring reference

RepoSentry v1 evaluates 15 checks. Every passing check contributes equally to the total score.

- 90–100: Excellent
- 75–89: Good
- 55–74: Fair
- 0–54: Needs work

The score is a lightweight documentation and repository-hygiene signal. It does not assess vulnerabilities, test coverage, runtime correctness, maintainability of source code, or project popularity. A missing signal is an improvement opportunity, not proof that a repository is defective.
````

## `docs/architecture.md`

````markdown
# Architecture notes

## Request flow

1. The browser submits a repository URL to `POST /api/analyze`.
2. `validation.js` accepts only HTTPS GitHub repository URLs and extracts owner/repository.
3. `github.js` retrieves repository metadata, the default branch tree, and README text.
4. `analyze.js` combines the input with pure checks and scoring functions.
5. The browser renders the returned JSON using DOM text nodes, not interpolated HTML.

## Boundaries

- `src/analyzer/` contains deterministic functions and does not make network requests.
- `src/server/` owns HTTP concerns, GitHub API calls, request limits, and static asset delivery.
- `src/public/` contains a dependency-free browser interface.
- `tests/` uses Node's built-in test runner.

## Security considerations

- The server only constructs GitHub API URLs from validated owner/repository segments.
- No repository code is downloaded and executed.
- The UI uses `textContent` for untrusted repository metadata.
- Request bodies have a small size limit and analysis requests are rate-limited per client address.
- The server does not expose a token endpoint or return environment variables.
- Link targets are extracted only; they are not fetched in this version.

## Scoring

All checks currently have equal weight. This keeps the score explainable and avoids implying that a heuristic is an objective measure of software quality. Future scoring profiles should be versioned and documented.
````

## `docs/screenshots/dashboard-placeholder.svg`

````xml
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="680" viewBox="0 0 1200 680" role="img" aria-labelledby="title desc">
  <title id="title">RepoSentry dashboard screenshot placeholder</title>
  <desc id="desc">A placeholder graphic indicating where a real dashboard screenshot should be added.</desc>
  <rect width="1200" height="680" rx="24" fill="#0b1020"/>
  <rect x="38" y="38" width="1124" height="604" rx="18" fill="#111a2d" stroke="#26334c"/>
  <rect x="68" y="68" width="34" height="34" rx="9" fill="#6ca7ff"/>
  <text x="119" y="92" fill="#edf3ff" font-family="Arial,sans-serif" font-size="25" font-weight="700">reposentry</text>
  <text x="600" y="300" fill="#edf3ff" font-family="Arial,sans-serif" font-size="42" text-anchor="middle" font-weight="700">Dashboard screenshot goes here</text>
  <text x="600" y="350" fill="#8c9ab3" font-family="Arial,sans-serif" font-size="21" text-anchor="middle">Run the app, capture the results screen, and replace this placeholder.</text>
</svg>
````

## `eslint.config.js`

````javascript
import js from "@eslint/js";

export default [
  { ignores: ["dist/**", "node_modules/**"] },
  js.configs.recommended,
  {
    files: ["**/*.js"],
    languageOptions: {
      ecmaVersion: "latest",
      sourceType: "module",
      globals: {
        console: "readonly", process: "readonly", Buffer: "readonly",
        URL: "readonly", URLSearchParams: "readonly", fetch: "readonly",
        AbortController: "readonly", setTimeout: "readonly", clearTimeout: "readonly",
        setInterval: "readonly", clearInterval: "readonly", __dirname: "readonly",
        document: "readonly", window: "readonly", navigator: "readonly",
        localStorage: "readonly", Blob: "readonly",
        AbortSignal: "readonly", HTMLElement: "readonly", FormData: "readonly"
      }
    },
    rules: {
      "no-unused-vars": ["error", { "argsIgnorePattern": "^_", "varsIgnorePattern": "^_" }],
      "no-console": "off",
      "no-constant-condition": "error",
      "eqeqeq": ["error", "always"],
      "curly": ["error", "all"],
      "prefer-const": "error"
    }
  }
];
````

## `examples/analyze.http`

````text
### Service health
GET http://localhost:3000/api/health

### Analyze a public repository
POST http://localhost:3000/api/analyze
Content-Type: application/json

{
  "repositoryUrl": "https://github.com/nodejs/node"
}
````

## `package.json`

````json
{
  "name": "reposentry",
  "version": "1.0.0",
  "private": false,
  "description": "An intelligent GitHub repository health analyzer with actionable improvement reports.",
  "type": "module",
  "engines": {
    "node": ">=20.0.0"
  },
  "scripts": {
    "start": "node src/server/index.js",
    "dev": "node --watch src/server/index.js",
    "test": "node --test",
    "lint": "eslint .",
    "format": "prettier --write .",
    "build": "node scripts/build.js"
  },
  "devDependencies": {
    "eslint": "^9.17.0",
    "prettier": "^3.4.2",
    "@eslint/js": "^9.17.0"
  },
  "license": "MIT"
}
````

## `scripts/build.js`

````javascript
import { cp, mkdir, rm } from "node:fs/promises";
import { join } from "node:path";

const root = process.cwd();
const output = join(root, "dist");
await rm(output, { recursive: true, force: true });
await mkdir(output, { recursive: true });
await cp(join(root, "src"), join(output, "src"), { recursive: true });
await cp(join(root, "package.json"), join(output, "package.json"));
await cp(join(root, "README.md"), join(output, "README.md"));
await cp(join(root, "LICENSE"), join(output, "LICENSE"));
console.log("Build complete: source and browser assets copied to dist/.");
console.log("Run the built server with `cd dist && npm start`.");
````

## `src/analyzer/analyze.js`

````javascript
import { assessReadme } from "./markdown.js";
import { calculateHealthScore } from "./score.js";

const IMPORTANT_FILES = ["README.md", "LICENSE", "CONTRIBUTING.md", "CODE_OF_CONDUCT.md", ".gitignore"];
const SOURCE_EXTENSIONS = /\.(?:js|mjs|cjs|ts|tsx|jsx|py|java|go|rs|html|css)$/i;

function check(id, label, passed, detail, severity = "medium") {
  return { id, label, status: passed ? "pass" : "issue", detail, severity };
}

function recommendation(id, title, description, priority) {
  return { id, title, description, priority };
}

/** Analyze GitHub repository metadata, its root tree, and README content. */
export function analyzeRepository({ repository, files, readme }) {
  const fileNames = new Set(files.map((file) => file.path.toLowerCase()));
  const readmeData = assessReadme(readme);
  const knownPaths = new Set(files.map((file) => file.path));
  const brokenRelativeLinks = readmeData.links.filter((target) => {
    if (/^(?:https?:|mailto:|tel:|data:|\/\/)/i.test(target)) return false;
    let decoded;
    try { decoded = decodeURIComponent(target.split(/[?#]/, 1)[0]); } catch { return true; }
    if (!decoded) return false;
    const segments = [];
    for (const segment of decoded.split("/")) {
      if (!segment || segment === ".") continue;
      if (segment === "..") {
        if (segments.length === 0) return true;
        segments.pop();
      } else {
        segments.push(segment);
      }
    }
    return !knownPaths.has(segments.join("/"));
  });
  const checks = [
    check("readme", "README documentation", fileNames.has("readme.md") || fileNames.has("readme"), "A README helps visitors understand the project.", "high"),
    check("license", "Open-source license", Boolean(repository.license) || IMPORTANT_FILES.some((name) => name === "LICENSE" && fileNames.has(name.toLowerCase())), "A license explains how others may use and contribute to this project.", "high"),
    check("contributing", "Contribution guidelines", fileNames.has("contributing.md"), "Contribution instructions make collaboration easier."),
    check("conduct", "Code of conduct", fileNames.has("code_of_conduct.md"), "A code of conduct sets expectations for a welcoming community."),
    check("gitignore", "Git ignore rules", fileNames.has(".gitignore"), "Ignore rules help prevent generated and local files from entering version control."),
    check("description", "Repository description", Boolean(repository.description?.trim()), "A short description makes the repository easier to discover."),
    check("topics", "Repository topics", Array.isArray(repository.topics) && repository.topics.length > 0, "Topics improve repository categorization and discoverability."),
    check("source", "Source files", files.some((file) => SOURCE_EXTENSIONS.test(file.path)), "Source files were not detected in the repository root tree."),
    check("readme-title", "README title", readmeData.hasTitle, "Add a clear top-level heading to the README."),
    check("readme-detail", "README detail", readmeData.hasDescription, "Aim for at least 30 words explaining what the project does."),
    check("readme-sections", "README structure", readmeData.hasSections, "Use headings to organize documentation into useful sections."),
    check("readme-install", "Installation instructions", readmeData.hasInstall, "Document how users can install or set up the project."),
    check("readme-usage", "Usage examples", readmeData.hasUsage, "Include a quick-start example or common usage instructions."),
    check("readme-license", "License mentioned in README", readmeData.hasLicense || Boolean(repository.license), "Mention the project's license in its README."),
    check("readme-links", "Relative README links", brokenRelativeLinks.length === 0, brokenRelativeLinks.length ? `${brokenRelativeLinks.length} relative link target(s) do not match a path in the inspected root tree.` : "No broken relative links were found in the inspected repository root."),
  ];

  const recommendations = [];
  for (const item of checks.filter((entry) => entry.status === "issue")) {
    const descriptions = {
      readme: "Create a README.md with the project's purpose, setup steps, examples, and support details.",
      license: "Add a recognized open-source license, such as MIT, if you intend to accept reuse.",
      contributing: "Add CONTRIBUTING.md with setup instructions and pull-request expectations.",
      conduct: "Add a CODE_OF_CONDUCT.md to establish respectful community expectations.",
      gitignore: "Add a .gitignore for dependencies, build output, local environment files, and logs.",
      description: "Add a concise repository description in GitHub's About section.",
      topics: "Add a few accurate GitHub topics that describe the language, domain, and purpose.",
      source: "Check whether the default branch contains the expected source files or whether the project uses a nested layout.",
      "readme-title": "Start the README with a single descriptive H1 heading.",
      "readme-detail": "Explain the problem, intended users, and main capabilities in the README.",
      "readme-sections": "Add sections such as Features, Installation, Usage, and Roadmap.",
      "readme-install": "Add exact installation and setup commands.",
      "readme-usage": "Show at least one copyable example of the project in use.",
      "readme-license": "Add a license section to the README and link the license file.",
      "readme-links": "Fix relative Markdown links that do not resolve to a file or directory in the repository root tree.",
    };
    recommendations.push(recommendation(item.id, `Improve: ${item.label}`, descriptions[item.id], item.severity === "high" ? "high" : "medium"));
  }

  const score = calculateHealthScore(checks);
  return {
    schemaVersion: "1.0.0",
    analyzedAt: new Date().toISOString(),
    repository: {
      name: repository.full_name,
      description: repository.description,
      url: repository.html_url,
      defaultBranch: repository.default_branch,
      stars: repository.stargazers_count,
      forks: repository.forks_count,
      openIssues: repository.open_issues_count,
      language: repository.language,
      license: repository.license?.spdx_id ?? null,
      topics: repository.topics ?? [],
      archived: repository.archived,
    },
    score,
    checks,
    recommendations,
    readme: { ...readmeData, brokenRelativeLinks, links: readmeData.links.map((target) => ({ target, type: /^https?:\/\//i.test(target) ? "external" : "relative" })) },
    structure: {
      rootFileCount: files.length,
      directories: files.filter((file) => file.type === "dir").map((file) => file.name),
      files: files.map((file) => ({ name: file.name, path: file.path, type: file.type })),
    },
    limitations: ["Only the repository root tree and README are inspected in this version.", "External link availability is not verified. Relative links are checked against the inspected root tree only."],
  };
}
````

## `src/analyzer/markdown.js`

````javascript
const LINK_PATTERN = /!?(?:\[[^\]]*\])\((<[^>]+>|[^\s)]+)(?:\s+[^)]*)?\)/g;
const HEADING_PATTERN = /^#{1,6}\s+.+$/gm;

export function extractMarkdownLinks(markdown) {
  if (typeof markdown !== "string") {
    return [];
  }
  const links = [];
  for (const match of markdown.matchAll(LINK_PATTERN)) {
    const target = match[1].replace(/^<|>$/g, "").trim();
    if (target && !target.startsWith("#")) {
      links.push(target);
    }
  }
  return [...new Set(links)];
}

export function assessReadme(markdown) {
  const content = typeof markdown === "string" ? markdown.trim() : "";
  const words = content ? content.split(/\s+/).length : 0;
  const hasTitle = /^#\s+.+$/m.test(content);
  const hasDescription = words >= 30;
  const hasSections = (content.match(HEADING_PATTERN) ?? []).length >= 3;
  const hasInstall = /install|getting started|setup/i.test(content);
  const hasUsage = /usage|example|quick start/i.test(content);
  const hasLicense = /license/i.test(content);
  return {
    wordCount: words,
    hasTitle,
    hasDescription,
    hasSections,
    hasInstall,
    hasUsage,
    hasLicense,
    links: extractMarkdownLinks(content),
  };
}
````

## `src/analyzer/score.js`

````javascript
/** Convert analyzer findings into a transparent 0–100 score. */
export function calculateHealthScore(checks) {
  if (!Array.isArray(checks) || checks.length === 0) {
    return { score: 0, grade: "N/A", passed: 0, total: 0 };
  }

  const passed = checks.filter((check) => check.status === "pass").length;
  const score = Math.round((passed / checks.length) * 100);
  const grade = score >= 90 ? "Excellent" : score >= 75 ? "Good" : score >= 55 ? "Fair" : "Needs work";
  return { score, grade, passed, total: checks.length };
}
````

## `src/analyzer/validation.js`

````javascript
const GITHUB_HOSTS = new Set(["github.com", "www.github.com"]);

/** Parse a GitHub repository URL into its owner and repository name. */
export function parseRepositoryUrl(input) {
  if (typeof input !== "string" || input.trim().length === 0) {
    throw new TypeError("Enter a GitHub repository URL.");
  }

  let parsed;
  try {
    parsed = new URL(input.trim());
  } catch {
    throw new TypeError("Enter a valid URL, such as https://github.com/nodejs/node.");
  }

  if (parsed.protocol !== "https:" || !GITHUB_HOSTS.has(parsed.hostname.toLowerCase())) {
    throw new TypeError("Only HTTPS GitHub repository URLs are supported.");
  }

  const segments = parsed.pathname.split("/").filter(Boolean);
  if (segments.length !== 2) {
    throw new TypeError("Use a repository URL in the format github.com/owner/repository.");
  }

  const [owner, rawRepo] = segments;
  const repo = rawRepo.replace(/\.git$/i, "");
  const validSegment = /^[A-Za-z0-9](?:[A-Za-z0-9-]{0,38})$/;
  if (!validSegment.test(owner) || !/^[A-Za-z0-9_.-]{1,100}$/.test(repo) || repo === "." || repo === "..") {
    throw new TypeError("The repository owner or name contains unsupported characters.");
  }

  return { owner, repo };
}
````

## `src/public/app.js`

````javascript
const form = document.querySelector("#analyze-form");
const input = document.querySelector("#repository-url");
const button = document.querySelector("#analyze-button");
const status = document.querySelector("#status-message");
const results = document.querySelector("#results");
const exportButton = document.querySelector("#export-button");
let latestReport = null;

function setStatus(message) {
  status.textContent = message;
}

function createElement(tag, className, text) {
  const element = document.createElement(tag);
  if (className) element.className = className;
  if (text !== undefined) element.textContent = text;
  return element;
}

function renderChecks(checks) {
  const container = document.querySelector("#checks-list");
  container.replaceChildren();
  for (const item of checks) {
    const row = createElement("div", "check-row");
    row.append(createElement("span", `check-icon ${item.status}`, item.status === "pass" ? "✓" : "!"));
    const copy = createElement("div");
    copy.append(createElement("strong", "", item.label), createElement("p", "", item.detail));
    row.append(copy);
    container.append(row);
  }
  document.querySelector("#checks-count").textContent = `${checks.filter((item) => item.status === "pass").length}/${checks.length} passed`;
}

function renderRecommendations(items) {
  const container = document.querySelector("#recommendations-list");
  container.replaceChildren();
  if (items.length === 0) {
    container.append(createElement("p", "muted", "No recommendations right now. Keep maintaining your project."));
    return;
  }
  for (const item of items) {
    const card = createElement("div", "recommendation");
    card.append(createElement("div", `priority ${item.priority}`, `${item.priority} priority`));
    card.append(createElement("strong", "", item.title), createElement("p", "", item.description));
    container.append(card);
  }
}

function renderStructure(structure) {
  const container = document.querySelector("#structure-list");
  container.replaceChildren();
  for (const file of structure.files.slice(0, 80)) {
    container.append(createElement("span", "file-chip", `${file.type === "dir" ? "▸ " : ""}${file.path}`));
  }
  if (structure.files.length > 80) {
    container.append(createElement("span", "file-chip", `+ ${structure.files.length - 80} more`));
  }
  document.querySelector("#structure-count").textContent = `${structure.rootFileCount} entries`;
}

function renderReport(report) {
  latestReport = report;
  const { repository, score } = report;
  document.querySelector("#repo-name").textContent = repository.name;
  document.querySelector("#repo-description").textContent = repository.description || "No repository description provided.";
  document.querySelector("#score-value").textContent = score.score;
  document.querySelector("#score-grade").textContent = score.grade;
  document.querySelector("#score-summary").textContent = `${score.passed} of ${score.total} checks passed`;
  document.querySelector("#score-ring").style.setProperty("--progress", `${score.score}%`);
  document.querySelector("#stat-stars").textContent = repository.stars.toLocaleString();
  document.querySelector("#stat-forks").textContent = repository.forks.toLocaleString();
  document.querySelector("#stat-issues").textContent = repository.openIssues.toLocaleString();
  document.querySelector("#stat-files").textContent = report.structure.rootFileCount.toLocaleString();
  document.querySelector("#limitations").textContent = `Scope notes: ${report.limitations.join(" ")}`;
  renderChecks(report.checks);
  renderRecommendations(report.recommendations);
  renderStructure(report.structure);
  results.classList.remove("hidden");
  results.scrollIntoView({ behavior: window.matchMedia("(prefers-reduced-motion: reduce)").matches ? "auto" : "smooth", block: "start" });
}

form.addEventListener("submit", async (event) => {
  event.preventDefault();
  if (!input.checkValidity()) {
    input.reportValidity();
    return;
  }
  button.disabled = true;
  button.querySelector("span:first-child").textContent = "Analyzing…";
  setStatus("Connecting to GitHub and inspecting repository files…");
  results.classList.add("hidden");
  try {
    const response = await fetch("/api/analyze", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ repositoryUrl: input.value.trim() }),
    });
    const payload = await response.json();
    if (!response.ok) throw new Error(payload.error || "Analysis failed. Please try again.");
    renderReport(payload);
    setStatus("Analysis complete.");
  } catch (error) {
    setStatus(error.message || "Something went wrong. Please try again.");
  } finally {
    button.disabled = false;
    button.querySelector("span:first-child").textContent = "Analyze repository";
  }
});

exportButton.addEventListener("click", () => {
  if (!latestReport) return;
  const blob = new Blob([JSON.stringify(latestReport, null, 2)], { type: "application/json" });
  const url = URL.createObjectURL(blob);
  const anchor = createElement("a");
  anchor.href = url;
  anchor.download = `reposentry-${latestReport.repository.name.replaceAll("/", "-")}.json`;
  document.body.append(anchor);
  anchor.click();
  anchor.remove();
  URL.revokeObjectURL(url);
});
````

## `src/public/index.html`

````html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#0b1020" />
    <meta name="description" content="Analyze GitHub repository health and get actionable improvement recommendations." />
    <title>RepoSentry — Repository Health Analyzer</title>
    <link rel="stylesheet" href="/styles.css" />
    <script type="module" src="/app.js"></script>
  </head>
  <body>
    <a class="skip-link" href="#main">Skip to content</a>
    <header class="topbar">
      <a class="brand" href="/" aria-label="RepoSentry home"><span class="brand-mark">R</span><span>repo<span class="brand-accent">sentry</span></span></a>
      <nav aria-label="Main navigation"><a href="#how-it-works">How it works</a><a href="https://github.com" target="_blank" rel="noreferrer">GitHub ↗</a></nav>
    </header>
    <main id="main">
      <section class="hero">
        <div class="eyebrow"><span class="pulse"></span> DEVELOPER TOOLKIT / REPOSITORY INTELLIGENCE</div>
        <h1>Ship better repositories.<br /><span>One check at a time.</span></h1>
        <p class="hero-copy">A clear picture of your repository's health, documentation, and maintainability — with practical next steps.</p>
        <form id="analyze-form" class="analyze-form">
          <label class="sr-only" for="repository-url">GitHub repository URL</label>
          <span class="input-icon" aria-hidden="true">⌘</span>
          <input id="repository-url" name="repositoryUrl" type="url" placeholder="https://github.com/owner/repository" autocomplete="url" required aria-describedby="input-help" />
          <button id="analyze-button" type="submit"><span>Analyze repository</span><span aria-hidden="true">→</span></button>
        </form>
        <p id="input-help" class="input-help">Public GitHub repositories · No account required · Read-only analysis</p>
        <p id="status-message" class="status-message" role="status" aria-live="polite"></p>
      </section>

      <section id="results" class="results hidden" aria-label="Repository analysis results">
        <div class="results-heading"><div><div class="eyebrow">ANALYSIS REPORT</div><h2 id="repo-name">Repository</h2><p id="repo-description" class="muted"></p></div><button id="export-button" class="button-secondary" type="button">↓ Export JSON</button></div>
        <div class="overview-grid">
          <article class="panel score-panel"><div class="panel-label">REPOSITORY HEALTH</div><div class="score-wrap"><div id="score-ring" class="score-ring"><div><strong id="score-value">—</strong><span>/ 100</span></div></div><div><h3 id="score-grade">Awaiting analysis</h3><p id="score-summary" class="muted">Your report will appear here.</p></div></div></article>
          <article class="panel stats-panel"><div class="panel-label">REPOSITORY SNAPSHOT</div><div class="stats-grid"><div><strong id="stat-stars">—</strong><span>Stars</span></div><div><strong id="stat-forks">—</strong><span>Forks</span></div><div><strong id="stat-issues">—</strong><span>Open issues</span></div><div><strong id="stat-files">—</strong><span>Root entries</span></div></div></article>
        </div>
        <div class="content-grid">
          <article class="panel"><div class="section-heading"><div><div class="panel-label">QUALITY REVIEW</div><h3>Health checks</h3></div><span id="checks-count" class="count-pill"></span></div><div id="checks-list" class="checks-list"></div></article>
          <article class="panel recommendations-panel"><div class="panel-label">YOUR NEXT MOVES</div><h3>Recommendations</h3><div id="recommendations-list" class="recommendations-list"></div></article>
        </div>
        <article class="panel structure-panel"><div class="section-heading"><div><div class="panel-label">PROJECT INSPECTOR</div><h3>Root structure</h3></div><span id="structure-count" class="count-pill"></span></div><div id="structure-list" class="structure-list"></div></article>
        <p id="limitations" class="limitations"></p>
      </section>

      <section id="how-it-works" class="how-section"><div class="eyebrow">BUILT FOR OPEN SOURCE</div><h2>Clarity before complexity.</h2><div class="feature-grid"><article><span class="feature-number">01</span><h3>Inspect</h3><p>Read repository metadata, its root structure, and README content through GitHub's public API.</p></article><article><span class="feature-number">02</span><h3>Understand</h3><p>Run transparent checks for documentation, project essentials, and repository hygiene.</p></article><article><span class="feature-number">03</span><h3>Improve</h3><p>Get prioritized recommendations and export a report you can keep or share.</p></article></div></section>
    </main>
    <footer><a class="brand" href="/"><span class="brand-mark">R</span><span>repo<span class="brand-accent">sentry</span></span></a><span>Open source · MIT License · Read-only by design</span></footer>
  </body>
</html>
````

## `src/public/styles.css`

````css
:root{color-scheme:dark;--bg:#0b1020;--surface:#111a2d;--surface-2:#151f35;--border:#26334c;--text:#edf3ff;--muted:#8c9ab3;--blue:#6ca7ff;--cyan:#5de0d0;--green:#61d6a4;--red:#ff7f91;--amber:#f4c66b;font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;font-synthesis:none;text-rendering:optimizeLegibility}*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% -20%,#1a2b4a 0,transparent 48%),var(--bg);color:var(--text);min-height:100vh}.skip-link{position:absolute;left:-999px;top:8px;background:white;color:#111;padding:10px;z-index:5}.skip-link:focus{left:8px}.topbar,footer{max-width:1160px;margin:auto;padding:24px 28px;display:flex;align-items:center;justify-content:space-between}.brand{display:inline-flex;gap:10px;align-items:center;text-decoration:none;color:var(--text);font-size:18px;font-weight:750;letter-spacing:-.5px}.brand-mark{width:30px;height:30px;border-radius:9px;display:grid;place-items:center;background:linear-gradient(135deg,#6ca7ff,#5de0d0);color:#07101f;font-weight:900}.brand-accent{color:var(--blue)}nav{display:flex;gap:26px}nav a{font-size:13px;color:var(--muted);text-decoration:none}nav a:hover{color:var(--text)}main{max-width:1040px;margin:auto;padding:40px 28px 80px}.hero{text-align:center;padding:72px 0 68px}.eyebrow,.panel-label{font-size:10px;font-weight:800;letter-spacing:1.7px;color:var(--cyan)}.eyebrow{display:flex;justify-content:center;align-items:center;gap:9px}.pulse{width:7px;height:7px;background:var(--green);border-radius:50%;box-shadow:0 0 12px var(--green)}h1{font-size:clamp(42px,7vw,72px);letter-spacing:-3.8px;line-height:1.04;margin:25px 0 18px}h1 span{background:linear-gradient(90deg,#75aaff,#63e2d3);background-clip:text;color:transparent}.hero-copy{max-width:590px;margin:0 auto;color:var(--muted);line-height:1.7;font-size:16px}.analyze-form{max-width:720px;margin:34px auto 12px;padding:7px;display:flex;align-items:center;gap:12px;border:1px solid #354968;background:#111a2c;border-radius:14px;box-shadow:0 16px 50px #0005}.input-icon{padding-left:13px;color:var(--blue);font-size:20px}.analyze-form input{min-width:0;flex:1;background:transparent;border:0;outline:0;color:var(--text);font:inherit;font-size:14px;padding:13px 0}.analyze-form input::placeholder{color:#687792}.analyze-form button,.button-secondary{border:0;border-radius:9px;background:linear-gradient(110deg,#6ca7ff,#5de0d0);color:#07101f;font-weight:800;padding:13px 17px;display:flex;gap:18px;align-items:center;cursor:pointer}.analyze-form button:disabled{opacity:.6;cursor:wait}.input-help,.status-message{font-size:11px;color:var(--muted)}.status-message{min-height:18px;color:var(--amber)}.results{padding:20px 0 60px}.hidden{display:none!important}.results-heading,.section-heading{display:flex;justify-content:space-between;align-items:center;gap:20px}.results-heading h2{font-size:30px;letter-spacing:-1px;margin:9px 0 4px}.muted{color:var(--muted);font-size:13px;line-height:1.6;margin:5px 0}.button-secondary{background:#1b2941;color:var(--text);border:1px solid var(--border);font-size:12px}.overview-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin:22px 0}.panel{background:linear-gradient(145deg,#121d32,#0f182a);border:1px solid var(--border);border-radius:15px;padding:22px;min-width:0}.score-wrap{display:flex;align-items:center;gap:20px;margin-top:18px}.score-ring{width:104px;height:104px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--cyan) var(--progress,0%),#26354d 0);position:relative;flex-shrink:0}.score-ring:before{content:"";position:absolute;inset:8px;background:#111b2e;border-radius:50%}.score-ring>div{position:relative;text-align:center}.score-ring strong{font-size:27px}.score-ring span{font-size:10px;color:var(--muted)}h3{font-size:18px;margin:9px 0}.stats-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-top:28px}.stats-grid div{display:flex;flex-direction:column;gap:5px}.stats-grid strong{font-size:24px}.stats-grid span{font-size:11px;color:var(--muted)}.content-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:16px}.count-pill{font-size:11px;color:var(--muted);background:#1a2940;padding:6px 9px;border-radius:20px}.checks-list,.recommendations-list{display:grid;gap:9px;margin-top:18px}.check-row{display:flex;align-items:flex-start;gap:11px;padding:11px 0;border-bottom:1px solid #202d43}.check-icon{width:21px;height:21px;display:grid;place-items:center;border-radius:50%;font-size:12px;flex-shrink:0}.check-icon.pass{background:#173d38;color:var(--green)}.check-icon.issue{background:#422b36;color:var(--red)}.check-row strong,.recommendation strong{font-size:12px}.check-row p,.recommendation p{font-size:11px;color:var(--muted);margin:4px 0 0;line-height:1.5}.recommendation{padding:13px;background:#17243a;border:1px solid #263650;border-radius:10px}.priority{font-size:9px;text-transform:uppercase;letter-spacing:1px;color:var(--amber);margin-bottom:7px}.priority.high{color:var(--red)}.structure-panel{margin-top:16px}.structure-list{display:flex;flex-wrap:wrap;gap:8px;margin-top:17px}.file-chip{font:11px ui-monospace,SFMono-Regular,Consolas,monospace;color:#c2d1e9;background:#19263c;border:1px solid #2a3a55;border-radius:7px;padding:8px 10px}.limitations{font-size:11px;line-height:1.7;color:#75839b;margin-top:14px}.how-section{padding:70px 0 30px;border-top:1px solid #202d43}.how-section>.eyebrow{justify-content:flex-start}.how-section h2{font-size:34px;letter-spacing:-1.4px;margin:12px 0 30px}.feature-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}.feature-grid article{border-top:1px solid #34435d;padding-top:17px}.feature-number{color:var(--cyan);font:12px ui-monospace,monospace}.feature-grid h3{margin:13px 0 8px}.feature-grid p{font-size:12px;color:var(--muted);line-height:1.7;margin:0}footer{border-top:1px solid #202d43;color:var(--muted);font-size:11px}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}:focus-visible{outline:2px solid var(--cyan);outline-offset:3px}@media(max-width:720px){main{padding:20px 18px 55px}.topbar,footer{padding:18px}.hero{padding:62px 0 48px}h1{letter-spacing:-2.4px}.analyze-form{align-items:stretch;flex-wrap:wrap}.analyze-form input{flex-basis:calc(100% - 65px)}.analyze-form button{width:100%;justify-content:center}.overview-grid,.content-grid{grid-template-columns:1fr}.stats-grid{grid-template-columns:repeat(4,1fr)}.feature-grid{grid-template-columns:1fr;gap:24px}.results-heading{align-items:flex-start;flex-direction:column}.results-heading h2{font-size:25px}footer{gap:14px;align-items:flex-start;flex-direction:column}}@media(prefers-reduced-motion:no-preference){.panel,.feature-grid article{transition:border-color .2s ease,transform .2s ease}.panel:hover{border-color:#405777}.feature-grid article:hover{transform:translateY(-3px)}}
````

## `src/server/github.js`

````javascript
const API_ROOT = "https://api.github.com";
const REQUEST_TIMEOUT_MS = 12_000;

export class GitHubApiError extends Error {
  constructor(message, status = 502) {
    super(message);
    this.name = "GitHubApiError";
    this.status = status;
  }
}

async function githubGet(path) {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), REQUEST_TIMEOUT_MS);
  const headers = {
    Accept: "application/vnd.github+json",
    "X-GitHub-Api-Version": "2022-11-28",
    "User-Agent": "RepoSentry/1.0",
  };
  if (process.env.GITHUB_TOKEN) {
    headers.Authorization = `Bearer ${process.env.GITHUB_TOKEN}`;
  }

  try {
    const response = await fetch(`${API_ROOT}${path}`, { headers, signal: controller.signal });
    if (!response.ok) {
      if (response.status === 404) {
        throw new GitHubApiError("Repository not found or not publicly accessible.", 404);
      }
      if (response.status === 403 || response.status === 429) {
        throw new GitHubApiError("GitHub API rate limit reached. Try again later or configure GITHUB_TOKEN.", 429);
      }
      throw new GitHubApiError(`GitHub API returned ${response.status}.`, 502);
    }
    return await response.json();
  } catch (error) {
    if (error.name === "AbortError") {
      throw new GitHubApiError("GitHub did not respond before the request timed out.", 504);
    }
    if (error instanceof GitHubApiError) {
      throw error;
    }
    throw new GitHubApiError("Unable to reach GitHub. Check your connection and try again.", 502);
  } finally {
    clearTimeout(timeout);
  }
}

export async function fetchRepositoryData(owner, repo) {
  const encodedOwner = encodeURIComponent(owner);
  const encodedRepo = encodeURIComponent(repo);
  const repository = await githubGet(`/repos/${encodedOwner}/${encodedRepo}`);
  const branch = encodeURIComponent(repository.default_branch);
  const [tree, readme] = await Promise.all([
    githubGet(`/repos/${encodedOwner}/${encodedRepo}/git/trees/${branch}`),
    fetchReadme(encodedOwner, encodedRepo),
  ]);

  return {
    repository,
    files: Array.isArray(tree.tree) ? tree.tree.filter((item) => item.type === "blob" || item.type === "tree") : [],
    readme,
  };
}

async function fetchReadme(owner, repo) {
  try {
    const response = await fetch(`${API_ROOT}/repos/${owner}/${repo}/readme`, {
      headers: {
        Accept: "application/vnd.github.raw+json",
        "X-GitHub-Api-Version": "2022-11-28",
        "User-Agent": "RepoSentry/1.0",
        ...(process.env.GITHUB_TOKEN ? { Authorization: `Bearer ${process.env.GITHUB_TOKEN}` } : {}),
      },
      signal: AbortSignal.timeout(REQUEST_TIMEOUT_MS),
    });
    if (response.status === 404) {
      return "";
    }
    if (!response.ok) {
      throw new GitHubApiError("Unable to retrieve the repository README.", 502);
    }
    return await response.text();
  } catch (error) {
    if (error instanceof GitHubApiError) {
      throw error;
    }
    if (error.name === "TimeoutError") {
      throw new GitHubApiError("GitHub README request timed out.", 504);
    }
    throw new GitHubApiError("Unable to retrieve the repository README.", 502);
  }
}
````

## `src/server/index.js`

````javascript
import { createServer } from "node:http";
import { readFile, stat } from "node:fs/promises";
import { extname, join, normalize } from "node:path";
import { fileURLToPath } from "node:url";
import { analyzeRepository } from "../analyzer/analyze.js";
import { parseRepositoryUrl } from "../analyzer/validation.js";
import { fetchRepositoryData, GitHubApiError } from "./github.js";

const ROOT = fileURLToPath(new URL("../../", import.meta.url));
const PUBLIC_DIR = join(ROOT, "src", "public");
const PORT = Number.parseInt(process.env.PORT ?? "3000", 10);
const MAX_BODY_BYTES = 4_096;
const WINDOW_MS = 60_000;
const MAX_REQUESTS = 20;
const clients = new Map();

function sendJson(response, status, data) {
  response.writeHead(status, {
    "Content-Type": "application/json; charset=utf-8",
    "Cache-Control": "no-store",
    "X-Content-Type-Options": "nosniff",
  });
  response.end(JSON.stringify(data));
}

function isRateLimited(request) {
  const key = request.socket.remoteAddress ?? "unknown";
  const now = Date.now();
  const current = clients.get(key) ?? { start: now, count: 0 };
  if (now - current.start > WINDOW_MS) {
    current.start = now;
    current.count = 0;
  }
  current.count += 1;
  clients.set(key, current);
  return current.count > MAX_REQUESTS;
}

async function readJson(request) {
  let body = "";
  for await (const chunk of request) {
    body += chunk;
    if (Buffer.byteLength(body) > MAX_BODY_BYTES) {
      throw Object.assign(new Error("Request body is too large."), { status: 413 });
    }
  }
  try {
    return JSON.parse(body);
  } catch {
    throw Object.assign(new Error("Request body must be valid JSON."), { status: 400 });
  }
}

async function serveStatic(pathname, response) {
  const requested = pathname === "/" ? "/index.html" : pathname;
  const safePath = normalize(requested).replace(/^([.][.][/\\])+/, "");
  const filePath = join(PUBLIC_DIR, safePath);
  if (!filePath.startsWith(PUBLIC_DIR)) {
    response.writeHead(403).end("Forbidden");
    return;
  }
  try {
    if (!(await stat(filePath)).isFile()) {
      throw new Error("Not a file");
    }
    const content = await readFile(filePath);
    const types = { ".html": "text/html; charset=utf-8", ".css": "text/css; charset=utf-8", ".js": "text/javascript; charset=utf-8", ".svg": "image/svg+xml" };
    response.writeHead(200, {
      "Content-Type": types[extname(filePath)] ?? "application/octet-stream",
      "X-Content-Type-Options": "nosniff",
      "Referrer-Policy": "strict-origin-when-cross-origin",
      "Content-Security-Policy": "default-src 'self'; connect-src 'self'; img-src 'self' data:; style-src 'self'; script-src 'self'; base-uri 'none'; frame-ancestors 'none'",
    });
    response.end(content);
  } catch {
    response.writeHead(404, { "Content-Type": "text/plain; charset=utf-8" }).end("Not found");
  }
}

const server = createServer(async (request, response) => {
  const url = new URL(request.url ?? "/", `http://${request.headers.host ?? "localhost"}`);
  if (request.method === "GET" && url.pathname === "/api/health") {
    sendJson(response, 200, { status: "ok", service: "reposentry" });
    return;
  }

  if (request.method === "POST" && url.pathname === "/api/analyze") {
    if (isRateLimited(request)) {
      sendJson(response, 429, { error: "Too many analysis requests. Wait a minute and try again." });
      return;
    }
    try {
      const body = await readJson(request);
      const { owner, repo } = parseRepositoryUrl(body.repositoryUrl);
      const data = await fetchRepositoryData(owner, repo);
      sendJson(response, 200, analyzeRepository(data));
    } catch (error) {
      const status = error instanceof GitHubApiError ? error.status : error.status ?? (error instanceof TypeError ? 400 : 500);
      sendJson(response, status, { error: error.message || "An unexpected error occurred." });
    }
    return;
  }

  if (request.method === "GET") {
    await serveStatic(url.pathname, response);
    return;
  }
  sendJson(response, 405, { error: "Method not allowed." });
});

server.listen(PORT, () => {
  console.log(`RepoSentry is running at http://localhost:${PORT}`);
});
````

## `tests/analyze.test.js`

````javascript
import test from "node:test";
import assert from "node:assert/strict";
import { analyzeRepository } from "../src/analyzer/analyze.js";

const repository = { full_name: "sample/project", description: "A sample project", html_url: "https://github.com/sample/project", default_branch: "main", stargazers_count: 4, forks_count: 2, open_issues_count: 1, language: "JavaScript", license: { spdx_id: "MIT" }, topics: ["javascript"], archived: false };

test("produces a structured report with checks and recommendations", () => {
  const report = analyzeRepository({ repository, files: [{ name: "index.js", path: "index.js", type: "blob" }, { name: "README.md", path: "README.md", type: "blob" }], readme: "# Sample\n\nThis is a sufficiently detailed project README description for a test.\n\n## Installation\n\n## Usage\n\n[Docs](https://example.com) [Missing](missing.md)" });
  assert.equal(report.repository.name, "sample/project");
  assert.equal(report.schemaVersion, "1.0.0");
  assert.ok(report.score.score >= 0 && report.score.score <= 100);
  assert.ok(Array.isArray(report.checks));
  assert.ok(report.recommendations.some((item) => item.id === "contributing"));
  assert.equal(report.readme.links[0].type, "external");
  assert.deepEqual(report.readme.brokenRelativeLinks, ["missing.md"]);
});
````

## `tests/markdown.test.js`

````javascript
import test from "node:test";
import assert from "node:assert/strict";
import { assessReadme, extractMarkdownLinks } from "../src/analyzer/markdown.js";

test("extracts unique Markdown links and ignores heading anchors", () => {
  const links = extractMarkdownLinks("[Docs](https://example.com) [Local](./docs.md) [Again](https://example.com) [Anchor](#top)");
  assert.deepEqual(links, ["https://example.com", "./docs.md"]);
});

test("assesses README content", () => {
  const result = assessReadme("# Project\n\nA useful project description with enough words to explain the purpose and intended audience clearly.\n\n## Installation\n\n## Usage\n\n## License");
  assert.equal(result.hasTitle, true);
  assert.equal(result.hasInstall, true);
  assert.equal(result.hasUsage, true);
  assert.equal(result.hasSections, true);
});

test("handles missing README content", () => {
  assert.equal(assessReadme("").wordCount, 0);
  assert.deepEqual(extractMarkdownLinks(null), []);
});
````

## `tests/score.test.js`

````javascript
import test from "node:test";
import assert from "node:assert/strict";
import { calculateHealthScore } from "../src/analyzer/score.js";

test("calculates score and grade", () => {
  const result = calculateHealthScore([{ status: "pass" }, { status: "pass" }, { status: "issue" }, { status: "pass" }]);
  assert.deepEqual(result, { score: 75, grade: "Good", passed: 3, total: 4 });
});

test("handles empty checks safely", () => {
  assert.deepEqual(calculateHealthScore([]), { score: 0, grade: "N/A", passed: 0, total: 0 });
});
````

## `tests/validation.test.js`

````javascript
import test from "node:test";
import assert from "node:assert/strict";
import { parseRepositoryUrl } from "../src/analyzer/validation.js";

test("parses a standard GitHub repository URL", () => {
  assert.deepEqual(parseRepositoryUrl("https://github.com/nodejs/node"), { owner: "nodejs", repo: "node" });
});

test("supports .git suffix and trailing slash", () => {
  assert.deepEqual(parseRepositoryUrl("https://github.com/octocat/hello-world.git/"), { owner: "octocat", repo: "hello-world" });
});

test("rejects non-GitHub and non-HTTPS URLs", () => {
  assert.throws(() => parseRepositoryUrl("https://example.com/a/b"), /Only HTTPS GitHub/);
  assert.throws(() => parseRepositoryUrl("http://github.com/a/b"), /Only HTTPS GitHub/);
});

test("rejects missing repository path and malformed input", () => {
  assert.throws(() => parseRepositoryUrl("not a url"), /valid URL/);
  assert.throws(() => parseRepositoryUrl("https://github.com/octocat"), /format/);
  assert.throws(() => parseRepositoryUrl(""), /Enter a GitHub/);
});
````
