---
toc: false
parent: Assess
title: Running a Headless Modernization Assessment
layout: pages
keywords: headless, modernization, assessment, agent, ai, mcp, skills, ama, map, 6r, automation
last_updated: December, 2026
summary: "Set up an AI agent with the Tidal MCP server and agent skills, then run a Modernization Assessment from your agent, one skill at a time."
sidebar: main_sidebar
permalink: headless-modernization-assessment.html
---

A headless Modernization Assessment lets you run the [Modernization Assessment](modernization-assessment.html) from an AI agent of your choice. The agent uses the Tidal MCP server to read and write your Tidal Accelerator workspace, and a set of agent skills to work through the assessment in order. You stay in control: the agent asks before it connects to your servers, and it never sets a transition type for an application until you confirm it.

## Prerequisites

Before you start, make sure you have:

- Tidal Tools installed and logged in to your workspace with `tidal login`. See [Getting Started with Tidal Tools](tidal-tools.html).
- An AI agent that supports MCP servers and agent skills.
- Node.js 22.20 or newer, to install the skills.
- Docker, if you want to analyze source code.
- A folder of evidence for each application, such as architecture diagrams, documentation, and source code. The folders can be laid out any way you like.
- Spreadsheets of your servers, database instances, and applications, if they are not in Tidal Accelerator yet.

Server discovery is optional. To use it, you also need one of:

- Linux or macOS with Python 3.10 to 3.14 and Machine Stats installed (`python3 -m pip install machine-stats`), with SSH access to your Linux and Unix servers.
- Windows with PowerShell and the Machine Stats Windows scripts, with WinRM access to your Windows servers.

See [Gather Machine Stats](machine_stats.html) for details. You do not need a hosts file: the agent builds one with you from the servers already in Tidal Accelerator.

## Set up your agent

1. Add the Tidal MCP server to your agent's MCP configuration. Most agents read a JSON file in this format, but where the file lives depends on your agent, so check its documentation.

   ```json
   {
     "mcpServers": {
       "tidal": {
         "command": "tidal",
         "args": ["mcp", "--working-dir", "[insert your evidence folder]"]
       }
     }
   }
   ```

   The `--working-dir` folder is the only place the Tidal MCP server can read files from, so point it at the folder that holds your evidence and spreadsheets.

2. Install the modernization assessment skills:

   ```bash
   npx skills add https://github.com/tidalmigrations/agent-skills/tree/main/skills/modernization-assessment
   ```

   The installer detects the agents on your machine and asks which ones to install the skills for. The skills follow the open [Agent Skills](https://agentskills.io) standard, so you can also copy the skill folders into your agent's skills directory yourself.

3. Start a new session in your agent and ask it to list its skills. You should see the skills that start with `tidal-`.

## Run the assessment

Ask your agent to run each skill by name, in this order.

1. Run `tidal-import-portfolio` once, to import your spreadsheets. It imports servers first, then database instances, then applications, so that each application can link to its servers and databases. The agent asks you when a column does not map clearly to a field.
2. Run `tidal-discoverer` for each application. Give the agent the application's name and environment, and its evidence folder. For that application, the agent:
   - uploads its diagrams and documentation
   - discovers its servers with Machine Stats, if you want to
   - analyzes its source code
   - generates its summary and insights
   - proposes its architecture type for you to confirm

   It then stops and lists the questions only the application owner can answer.
3. Run the owner interview for each application in Tidal Accelerator. See [Application Interview Best Practices](interviews.html). The answers are saved to the application, and the assessor reads them from there.
4. Once every application has been through discovery and its interview, run `tidal-assessor`. If you do not have a project yet, the agent offers to create one and asks which applications to include. It checks the evidence for every application and reports any gaps. Then it discusses a transition type with you for each application, in the order you choose, and writes it only after you confirm it.
5. Open the project overview in Tidal Accelerator and download the modernization deliverable. The agent gives you the link when it finishes.

{: .note }
Tidal Accelerator only produces a 'Recommended Transition Type' once a project has at least 5 applications and enough of their assessment data is complete. Until then the agent will tell you no recommendation is available. See [Transition Type Recommendations (6R)](transition-type-recommendations.html).

## Run a single step

Each step of discovery is also its own skill. Use these to redo one step for one application, for example after you add new evidence.

| Skill                      | What it does                                                                                                               |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `tidal-import-spreadsheet` | Maps and syncs a single spreadsheet or sheet.                                                                              |
| `tidal-upload-artifacts`   | Uploads an application's diagrams and documentation.                                                                       |
| `tidal-discover-servers`   | Gathers live data for an application's servers with Machine Stats.                                                         |
| `tidal-analyze-code`       | Runs source code analysis for an application.                                                                              |
| `tidal-generate-insights`  | Generates and saves an application's summary and insights. Run it again after the owner interview to bring in the answers. |
| `tidal-build-project`      | Creates a project on AWS, or adds applications to an existing one.                                                         |

## Prepare a MAP funding request (optional)

If you are applying for AWS MAP funding, run `tidal-map-funding-request` after `tidal-assessor`. You do not need it for an AMA, which ends with the modernization deliverable.

The skill needs the AWS Pricing Calculator MCP server. Add it to your agent's MCP configuration alongside the Tidal MCP server:

```json
{
  "mcpServers": {
    "aws-pricing-calculator-mcp-server": {
      "command": "npx",
      "args": ["-y", "sample-aws-pricing-calculator-mcp@latest"]
    }
  }
}
```

It does not need AWS credentials. See the [AWS Pricing Calculator MCP server](https://github.com/aws-samples/sample-aws-pricing-calculator-mcp) repository for details.

When you run the skill, the agent:

1. Checks that a transition type has been confirmed for the project's applications.
2. Generates workload profiles for the project. It asks whether to remove retired and retained applications from the project first, and which assessment completeness to use.
3. Builds on-demand, 1-year Savings Plan, and 3-year Savings Plan estimates in the AWS Pricing Calculator. It asks for the region and payment option, and asks before it saves the estimates as shareable links.
4. Saves the funding figures to the project.

The result is a draft for your review. Nothing is submitted to AWS. To review, edit, and download the funding request, see [Generating an AWS MAP Funding Request](map-funding-request.html).
