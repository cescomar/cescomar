# Hi, I'm Francesco

I'm a DevOps engineer in Italy. I work across Azure, AWS and on-premises infrastructure, with a focus on CI/CD security.

I led a migration from Azure DevOps Server to Services: 285 projects and about 1,000 build agents. I automate infrastructure with Terraform, Ansible, PowerShell and Python, and
coordinate vulnerability management and patching with SecOps.

## Can a pull request disable its own security check?

I opened one that added a command injection and turned off the rule that detects it. Two optional checks ran on the same merge commit. The one that read its configuration from the pull
request passed. The one configured in a separate repository failed.

So the check has to live where the author can't change it. [How I set it up](https://github.com/cescomar/adotaint/blob/main/docs/azure-pipelines.md#6-decide-who-can-change-the-check)

## Tools I build

- [adotaint](https://github.com/cescomar/adotaint) is an offline scanner for Azure Pipelines YAML, written in Go. It follows untrusted input through variables and templates into
scripts, and flags AI agents that run within reach of pipeline credentials.
- [adoscope](https://github.com/cescomar/adoscope) is a read-only audit of Azure DevOps organizations, written in PowerShell. It flags, for example, service connections open to every
pipeline in a project and production environments without approvals.

## Open pull requests

- [Checkov](https://github.com/bridgecrewio/checkov/pull/7881): exclude pre-release Terraform modules from version ranges
- [poutine](https://github.com/boostsecurityio/poutine/pull/474): detect `System.Debug` in any case, also in stages and jobs

Want to talk about CI/CD security or platform engineering? [Find me on LinkedIn](https://www.linkedin.com/in/francesco-marotta-10-2k/).
