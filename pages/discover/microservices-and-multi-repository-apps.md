---
title: How does Tidal Accelerator handle microservices and applications with multiple repositories?
layout: pages
parent: Discover
keywords: microservices, multiple repositories, application records, one repository per application, how many applications, ITSM lifecycle, source code analysis, import
last_updated: December, 2026
summary: "A repository is not a business application. Learn how to create application records and analyze grouped source when a capability spans microservices or more than one repository."
permalink: microservices-and-multi-repository-apps.html
---

A source code repository is not a business application. A business application is a logical grouping of software, services, data, and supporting technology that delivers a recognizable business capability and generally shares the same IT service management (ITSM) lifecycle. That means the capability is operated, supported, changed, maintained, and retired together. It does not mean every component must deploy at the same time, run on the same infrastructure, or live in one repository. In Tidal Accelerator, an application record represents that chosen boundary.

## When to keep one record or create more

A platform may be one business application or several. Keep related services in one record when they share ownership, operations, and a common change process. Create separate records when a module has a different accountable owner, can be changed or retired on its own, or truly needs a different modernization decision. A module or microservice is not automatically its own assessment unit. Do not split a platform only to produce more records.

A payments capability may span several microservices and repositories and still be one application record if they share the same lifecycle and owner. If payments, customer onboarding, and reporting are independently owned and would be modernized differently, they can be separate records. Record shared services, such as identity, as dependencies rather than copying them into every application.

## Import one row per application record

Add one spreadsheet row for each application record, not one row for each repository. Keep the original repository list. Store repository paths in the 'Source Code Location' field.

Map servers and databases by their exact names. Import servers, then database instances, then applications, as described in [Importing Data from Excel](import-from-excel.html#preparing-your-spreadsheet). One import row becomes one application record.

Model an application separately per environment only in three cases, in this priority order, most likely first:

1. It runs on independent hardware or VMs, so Prod is sized separately from UAT and Dev.
2. The environments have different support lifecycles. For example, Dev migrates before UAT.
3. The environments have diverged and have different code repositories or databases to analyze. This is unusual, but seen.

If none of these apply, keep one business application and record dev, UAT, and prod as its environments.

When one of these applies, a separate record per environment is the right model. That is consistent with [Bulk Editing Records](bulk-edits.html). A tenant-specific configuration is not a separate business application by default.

## Analyze grouped source for one application

Check out the related repositories and attach the results to that record's application ID. Pass each repository path to Tidal Tools in a single command. The tool treats all of those paths as source for the one application:

```bash
tidal analyze code /path/to/repo-a /path/to/repo-b --app-id [application-id]
```

The command does not automatically group repositories into applications or map every dependency for you.

See [Code Analysis Overview](code-analysis-overview.html) for language coverage and limits, and [Performing Source Code Analysis](analyze-source-code.html) for login, offline analysis, and Docker requirements.

## Recommended sequence

1. Agree the application boundaries with the people who own and operate the software.
2. Prepare the application records and their server and database mappings.
3. Analyze the grouped source and send the results to the matching application record.
4. If you are running a funded assessment, agree the in-scope records with your delivery partner before you treat the import as the final scope. An unresolved application boundary should not hold up the assessment. Document it as an exception, or escalate it in parallel, and continue.

When a shared service supports more than one application, record the dependency once and attribute costs so the same spend is not counted twice.

See also [What Is a Business Application?](https://tidalcloud.com/blog/what-is-a-business-application/).
