# HiveMind Community Documentation

![](https://github.com/JarbasHiveMind/HiveMind-assets/raw/master/logo/hivemind-512.png)

This repository holds the community documentation for HiveMind, the protocol that connects satellite devices to an [OpenVoiceOS](https://openvoiceos.github.io/beta-technical-manual/) instance.

Read the published site at [jarbashivemind.github.io/HiveMind-community-docs](https://jarbashivemind.github.io/HiveMind-community-docs/). You can also read the docs in a terminal with the [ovos-docs-viewer](https://github.com/OpenVoiceOS/ovos-docs-viewer).

## Contribute

Open an [issue](https://github.com/JarbasHiveMind/HiveMind-community-docs/issues) to report a wrong page, or a draft pull request to fix it. An issue needs a GitHub account, but no Git. Give the address of the page, the wrong text and the correct text if you know it.

- `dev` is the integration branch. Start your branch from `dev`. Then select `dev` by hand as the base of your pull request, because GitHub preselects `master`.
- `master` is the stable branch. Only this branch may deploy the published site, so a change on `dev` is not on the site until the maintainer brings it to `master`.
- The end of a page address gives its file. For example, `quickstart/` is `docs/quickstart.md` and `concepts/mesh/` is `docs/concepts/mesh.md`. The landing page of a section is the `index.md` in its folder: `satellites/` is `docs/satellites/index.md`. Edit the file on `dev`: use the branch menu on GitHub to change from `master` to `dev`.
- Without write access, [fork the repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) and open the pull request from your fork. When you create the fork, clear the option that copies only the default branch. The fork then has `dev` too.

An AI agent maintains these pages. A separate review agent checks each pull request before the merge. [AGENTS.md](AGENTS.md) has the build commands, the page rules and the review rules.

## Related projects

- [JarbasHiveMind](https://github.com/JarbasHiveMind): the org that hosts hivemind-core, the satellite clients and the bridges
- [OpenVoiceOS](https://github.com/OpenVoiceOS): the voice assistant that HiveMind connects to

![docs](https://github.com/JarbasHiveMind/HiveMind-community-docs/assets/33701864/3f241128-3dd3-47ef-857c-722e560328e9)
