# PlugLayer for Claude

This folder is the Claude directory edition of the PlugLayer plugin. It carries
the workflow skills, specialist agents and hosted MCP connection of the
[native Claude Code package](../README.md); adding, updating and connecting the
plugin are handled by the Claude directory.

PlugLayer deploys repositories, Docker images and Compose stacks to compute
dedicated to your project, wires databases and custom domains, sets up GitHub
deployments, checks app security, and repairs failed rollouts.

## Connect

Add PlugLayer from the Claude directory, then approve the browser OAuth
prompt for `https://mcp.pluglayer.com/mcp`. Never paste an API token into chat.

## Data and consent

PlugLayer stores what it needs to run and maintain your apps for as long as the
project or account exists:

- deployment records: projects, apps, domains, configuration, task status and logs;
- app governance documents and your saved preferences (user context), but only
  after you approve. Claude asks once; your answer is remembered. If you decline,
  nothing is saved and Claude will not ask again in that session, though it may
  ask once in a later one. You can also ask it to save at any time;
- prompts you save, and feedback that you choose to send. Claude offers feedback
  or bug reports when PlugLayer causes a problem and sends one only if you agree.

Prompts published by other users are shown to you and followed only after you
approve them. Your source code stays in your repository; PlugLayer does not keep a
copy of it. PlugLayer never stores conversation transcripts.

## Services used

Besides the PlugLayer connector (`https://mcp.pluglayer.com/mcp`), some skills
reach these services, only for the task you ask for:

- GitHub, through your own signed-in GitHub CLI (`gh`) and git on your computer,
  when you set up automatic deployments: it reads your repository's IDs and adds
  a workflow file. Claude never reads or copies your GitHub token.
- The PlugLayer API (`https://api.pluglayer.com`), when you deploy an image you
  built on your computer: Claude uploads that image archive in chunks using a
  one-time upload token.
- Container registries and git hosts you name, read by PlugLayer's servers to
  deploy your app.

- Homepage: https://pluglayer.com
- Privacy policy: https://pluglayer.com/privacy
- Terms: https://pluglayer.com/terms

This folder is generated from the native package in the PlugLayer source
repository. Edit the native package, not this copy.
