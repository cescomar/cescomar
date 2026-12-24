# Hi, I'm Francesco

I build and secure Azure DevOps platforms, and write open source tools that catch what pipelines leak.

At work I led a migration from Azure DevOps Server to Services: 285 projects and about 1,000 build agents.
What I learn there, I turn into tools anyone can run.

## What I build

**[adotaint](https://github.com/cescomar/adotaint)** finds injection and exposed credentials in Azure Pipelines YAML.
It follows a branch name or a parameter through variables and templates to the script that runs it, and flags AI agents
that run within reach of pipeline credentials. One offline binary. When it cannot read something, it says so.

**[adoscope](https://github.com/cescomar/adoscope)** audits the security and governance of an Azure DevOps organization, read-only:
credentials open to every pipeline, production without approvals, full-access tokens, unused paid licenses.
Each security check maps to the [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/).
On the [PowerShell Gallery](https://www.powershellgallery.com/packages/adoscope).

## Contributions in review

- [Checkov #7881](https://github.com/bridgecrewio/checkov/pull/7881): version ranges no longer select pre-release Terraform modules
- [poutine #474](https://github.com/boostsecurityio/poutine/pull/474): find `System.Debug` in Azure Pipelines whatever its case, also in stages and jobs

## Get in touch

Azure DevOps, CI/CD security, or a pipeline my tools get wrong: [LinkedIn](https://www.linkedin.com/in/francesco-marotta-10-2k/),
or an issue in the repository.
