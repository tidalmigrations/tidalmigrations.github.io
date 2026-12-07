---
title: How does Tidal Accelerator handle microservices and applications with multiple repositories?
layout: pages
parent: Discover
keywords: microservices, multiple repositories, application records, one repository per application, how many applications, ITSM lifecycle, source code analysis, import
last_updated: December, 2026
summary: "Learn how to group microservices and repositories into business applications for discovery and source code analysis."
permalink: microservices-and-multi-repository-apps.html
---

You don't need to create an application in Tidal Accelerator for every source code repository or microservice you discover.

A business application is a logical grouping of software, services, data, and supporting technology that delivers a recognizable business capability and generally shares the same IT service management (ITSM) lifecycle. The components don't have to be deployed at the same time or run on the same infrastructure.

## How many applications do I have?

A useful rule of thumb is to group components that generally share the same ITSM lifecycle and business ownership.

Consider a payments application made up of ten microservices across multiple source code repositories. If they collectively support the VP of Finance and are operated and maintained together, you would typically assess them as one business application.

Customer onboarding and reporting may be part of the same technical platform but have different business owners. This is a good reason to consider separate application records. You'll be able to interview the people accountable for each capability, understand their priorities and develop modernization recommendations that they can act on.

The objective is to identify business applications that can be migrated or modernized as cohesively as possible, with clear accountability for the decisions and changes involved.

## Development, UAT and Production

Model an application separately per environment only in these three scenarios, in order of precedence:

1. Your environments run on independent hardware or virtual machines, requiring separate sizing and migration planning.
2. Your environments have different support lifecycles. For example, you plan to migrate Dev before UAT.
3. Your environments have diverged and have different source code repositories or databases to analyze.

If none of these apply, keep one business application and record Dev, UAT and Prod as its environments.

Similarly, customer-specific configuration repositories do not typically warrant separate application records.

See [Bulk Editing Records](bulk-edits.html) for working with applications across environments.

## Importing your applications

If you've started your discovery with an export from GitHub, Azure DevOps or another source control system, retain that inventory and group the repositories by business application before importing.

Create one spreadsheet row per application record and associate the relevant servers and databases. Capture the source code locations in the 'Source Code Location' field, and retain your repository list for analysis.

Import your servers and database instances before importing your applications, ensuring their names match those referenced in your application spreadsheet.

See [Importing Data from Excel](import-from-excel.html#preparing-your-spreadsheet).

## Analyzing multiple repositories together

When an application spans multiple repositories, check out each repository locally and pass their paths to Tidal Tools in a single command:

```bash
tidal analyze code /path/to/repo-a /path/to/repo-b --app-id [application-id]
```

The analysis results will be associated with the same application in Tidal Accelerator. You decide which repositories belong to that application.

See [Performing Source Code Analysis](analyze-source-code.html) and [Code Analysis Overview](code-analysis-overview.html) for further details.

## Planning your modernization assessment

Confirm which business applications you're assessing with your customer and delivery partner. If you're uncertain about an application grouping, document the question or escalate it in parallel. Don't hold up a funded assessment while you resolve it. You can refine your application inventory as you learn more through discovery and interviews.

Where applications share infrastructure or services such as identity, capture those dependencies and allocate costs appropriately to avoid double counting.

For more on our approach, see [What Is a Business Application?](https://tidalcloud.com/blog/what-is-a-business-application/).
