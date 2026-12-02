<div align="center">
  <h1>Jean Naude</h1>
  <div class="contact"><span class="contact-link">jnaude60512@gmail.com</span> | <span class="contact-link">https://jeannaude.dev</span> | <span class="contact-link">https://linkedin.com/in/jean-naude/</span> | <span class="contact-link">https://github.com/twigglits</span></div>
</div>

<hr/>

<h2>SUMMARY</h2>
<div class="justify">
  Senior AI Engineer with 5+ years of production machine learning, now leading the AWS platform behind an internal AI operating system at IGrow Wealth Investments. Previously delivered production ML models for a major retailer and for financial-sector clients at Spatialedge, and co-founded a non-profit whose open-source epidemiology simulation software was used by the World Health Organization.<br>
  I build AI agents and workflows that automate complex work, using Claude Code, OpenCode, MCP servers and tools, A2A, ACP, Skills, agent orchestration, evals and Playwright testing. Strong MLOps background: GitLab and GitHub Actions CI/CD with vulnerability scanning, automated retraining and deployment, drift monitoring with Grafana and structured logging, SHAP explainability, Kubernetes, and pragmatic serving on GCP (Cloud Run, Vertex AI, Pub/Sub) and AWS (Bedrock, SageMaker, ECS). I ship observable, measurable improvements fast, and work best with hardworking people who communicate clearly and are open to feedback.
 </div>
<hr/>

<h2>EXPERIENCE</h2>
<table>
  <thead>
    <tr>
      <th>Senior AI Engineer — IGrow Wealth Investments</th>
      <th>Oct 2026 – Present</th>
    </tr>
  </thead>
</table>
<ul class="justify" style="margin-top:4px;">
  <li>Technical lead for the AWS platform behind IGrow's internal AI operating system: multi-account Terraform (dev, prod, management), IAM Identity Center access for the engineering team, code-owner reviews, and 180+ pull requests across 12 repositories</li>
  <li>Built release-on-merge CI/CD in GitHub Actions: production Terraform plans on every PR into main, then apply, database migrations and ECS deploys on merge, with guards against stale re-runs, IAM bootstrap stacks shipped through CI behind guardrails, and hardened pipelines (Trivy, pinned actions)</li>
  <li>Brought 7 internal applications onto AWS (ECS, Aurora PostgreSQL, S3, Cognito, WAF, Amazon MWAA/Airflow) through staged Terraform rollouts, with single sign-on through the platform, provisioning scripts and runbooks</li>
  <li>Built the platform's MCP server (OAuth through Amazon Cognito, company Google accounts only) so staff can grant access, wire up and share apps from an AI assistant, with confirmed, single-use, audited writes</li>
  <li>Designed and built a scheduled Python service that finds stalled rental applications, checks their documents with an Amazon Bedrock vision model and nudges applicants over a mobile messaging platform, with a labelled-set precision gate and and staggered rollout</li>
  <li>Built a nightly data mirror of the company's productivity monitoring software and a self-service productivity page where each employee sees only their own figures</li>
</ul>
<table style="margin-top:8px;">
  <thead>
    <tr>
      <th>Machine Learning Engineer — Spatialedge</th>
      <th>Jun 2021 – 2026</th>
    </tr>
  </thead>
</table>
<ul class="justify" style="margin-top:4px;">
  <li>Served as Technical Lead Engineer on two enterprise data applications providing optimized results in retail and financial sectors</li>
  <li>Mentored junior engineers and provided technical guidance to engineering teams while directing project execution and establishing the technical foundation for both projects</li>
  <li>Productionized and contributed to 8 machine learning models including Lead Time Forecasting, Demand Forecasting, and Interbranch Transfers Optimization in the Retail sector. And ATM replenishment forecasting and optimization in the Financial Sector</li>
  <li>Contributed development to various credit scoring models in the Financial sector, and mentored 5 junior engineers on software engineering best practices and approaches</li>
  <li>Developed Workforce Planning Optimization and Cash Replenishment Forecasting enterprise-grade data applications</li>
  <li>Implemented CI/CD pipelines using GitLab and GCP with Terraform for infrastructure automation</li>
 </ul>

<hr/>

<h2>SKILLS</h2>
<div class="justify">
  <strong>Tools:</strong> Claude Code, OpenCode, MCP tool setup, agent orchestration, testing frameworks, playwright, Claude Code agent orchestration pipelines, Generative AI workflows and orchestration
</div>
<div class="justify">
  <strong>Languages &amp; Frameworks:</strong> Python, C++, SQL, JavaScript, TypeScript, Ruby, Bash, C
</div>
<div class="justify">
  <strong>ML &amp; Data Science:</strong> PyTorch, Scikit-Learn, TensorFlow, Time Series Forecasting, Machine Learning, Computer Vision
</div>
<div class="justify">
  <strong>Infrastructure &amp; DevOps:</strong> GCP, Azure, Docker, Kubernetes, Terraform, CI/CD, Airflow, Dagster, Helm, Git, Linux
</div>
<div class="justify">
  <strong>Databases &amp; Systems:</strong> PostgreSQL, BigQuery, Redis, CUDA, GraphQL, Crow API
</div>

<hr/>

<h2>EDUCATION</h2>
<table>
  <thead>
    <tr>
      <th>ESIEE PARIS — Master’s of Science in Computer Science</th>
      <th>2019-2021</th>
    </tr>
  </thead>
</table>
<table style="margin-top:6px;">
  <thead>
    <tr>
      <th>Pearson Institute — Bachelor’s of Science in Information Technology</th>
      <th>2015-2018</th>
    </tr>
  </thead>
</table>

<hr/>

<h2>PROJECTS</h2>
<div><strong>VISS (Viral Infection Simulation Subsystem)</strong></div>
<div class="justify">github.com/twigglits/viss</div>
<ul class="justify" style="margin-top:4px;">
  <li>Engineered first open-source Viral Infection Simulation Subsystem providing valuable insights to the World Health Organization</li>
  <li>Implemented backend using Redis DB, C++, and Crow API with CUDA acceleration for high-performance epidemiological modeling</li>
  <li>Developed modular frontend using React and TypeScript with CSS Tailwind for interactive simulation visualization</li>
</ul>

<div style="margin-top:8px;"><strong>Spatialedge Analytics DF Auditor</strong></div>
<div class="justify">pypi.org/project/spatialedge-analytics-dfauditor</div>
<ul class="justify" style="margin-top:4px;">
  <li>Created DataFrame auditing and validation tools for machine learning pipeline quality assurance</li>
  <li>Published Python package to PyPI for broader community use in data science workflows</li>
</ul>

<hr/>

<h2>HACKATHON PROJECTS</h2>
<div><strong>Agent Containment Dead-Switch — AI Agent Evaluation Security</strong></div>
<div>Apart Research · AI Incident Response Sprint · Sep 2026</div>
<div>Project: <a href="https://apartresearch.com/sprints/projects/agentcontainmentdeadswitch-xe7s">https://apartresearch.com/sprints/projects/agentcontainmentdeadswitch-xe7s</a></div>
<div>Code: <a href="https://github.com/twigglits/agent-containment-dead-switch">https://github.com/twigglits/agent-containment-dead-switch</a></div>
<ul class="justify" style="margin-top:4px;">
  <li>Designed and built a fail-closed “dead-switch” that contains an AI agent under cyber-capability evaluation even if it fully compromises its sandbox VM and the supervisory VM above it: an off-host controller with run leases, a deletable egress chokepoint and a host-independent hardware reset, validated live on a three-node Hetzner fleet (Rust, Python, QEMU/KVM, Terraform)</li>
</ul>

<div style="margin-top:8px;"><strong>AI Kernel Killswitch — LLM Safety &amp; Containment</strong></div>
<div>Apart Research · Global South AI Safety Hackathon · Jun 2026</div>
<div>Project: <a href="https://apartresearch.com/sprints/projects/ai-kernel-killswitch-bj80">https://apartresearch.com/sprints/projects/ai-kernel-killswitch-bj80</a></div>
<div>Code: <a href="https://github.com/twigglits/AI_kernel_killswitch">https://github.com/twigglits/AI_kernel_killswitch</a></div>
<ul class="justify" style="margin-top:4px;">
  <li>Built a last-resort containment mechanism for self-hosted LLMs: a harness-gated killswitch that verifies an authenticated AES-256-GCM(KILL) payload embedded in a prompt, sets a fail-closed fuse, and fires two independent, irreversible erasure paths (LUKS crypto-shred)</li>
</ul>

<hr/>

<h2>CERTIFICATIONS</h2>
<div><strong>AGI Strategy — BlueDot Impact — 2026</strong></div>
<div class="justify">Issued Nov 2026 · Credential ID recvDtAHT5T054ZFr · https://bluedot.org/certification?id=recvDtAHT5T054ZFr</div>
<div><strong>AWS Certified AI Practitioner — Amazon Web Services — 2026</strong></div>
<div class="justify">Issued Sep 2026 · Expires Sep 2029 · Credential ID d5f69c7e1a5346f892c9fca47c120c09 (verify at aws.amazon.com/verification)</div>
<div><strong>Python for Data Science and Machine Learning Bootcamp — 2025</strong></div>
<div class="justify">https://www.udemy.com/certificate/UC-1fcc8e47-b153-45b2-b43b-7c117e1fd2db/</div>
<div><strong>Time Series Analysis, Forecasting and Machine Learning — 2025</strong></div>
<div class="justify">https://www.udemy.com/certificate/UC-a567a1fa-c83a-43d9-82ff-df5cdacb4d5e/</div>
<div><strong>React - The Complete Guide 2025 (incl. Next.js, Redux) — 2025</strong></div>
<div class="justify">https://www.udemy.com/certificate/UC-acdec4cd-ae82-4216-9cd3-212d2e0a63ee/</div>
<div><strong>Data Science and Machine Learning Bootcamp with R — 2019</strong></div>
<div class="justify">https://www.udemy.com/certificate/UC-65MDQ02B/</div>
<div><strong>Calculus 1 — 2019</strong></div>
<div class="justify">https://www.udemy.com/certificate/UC-37U23IL1/</div>

<hr/>

<h2>HOBBIES</h2>
<div class="justify">
  <strong>Exploring number theory</strong> — experimental work on the open <strong>Erdős–Straus conjecture</strong>, building four independent solution-counting engines (C, Rust, CUDA, Python) agreeing byte-for-byte to compute the largest per-prime dataset I can from my local machine (~278k hard-class primes up to 2×10⁹), confirming empirical lognormal laws via blind minima prediction, machine-verifying proof-attempt theorems, and extending the problem to the negative integers.
</div>
<div>Code: <a href="https://github.com/twigglits/erdos-straus-conjecture--expansion">https://github.com/twigglits/erdos-straus-conjecture--expansion</a></div>
<div class="justify" style="margin-top:6px;">
  Similar work on the open <strong>Collatz conjecture</strong>: exact arbitrary-precision counterexample searches in Rust and CUDA (1,257 selected starts above 2⁷¹, up to 8,198 bits, all reaching 1, each replayed and checked in Lean), and 200+ Lean 4 files of machine-checked lemmas and certificates behind written exclusions of whole families of nontrivial cycles and bounds on divergent orbits. The conjecture remains open: no counterexample or complete proof is claimed.
</div>
<div>Code: <a href="https://github.com/twigglits/collatz-conjecture--expansion">https://github.com/twigglits/collatz-conjecture--expansion</a></div>
