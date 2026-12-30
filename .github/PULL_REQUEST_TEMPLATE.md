# Description

Please include a summary of the change, the issue it fixes, and the relevant motivation and context.

Fixes #(issue)

## Scope

This repository is maintained as a close MoP 5.4.8 port of upstream Instance Spell Collector. Changes should fix this MoP port, improve 5.4.8 compatibility, or port existing upstream behavior.

Maintainer policy: if a feature does not exist upstream, it is not accepted in this MoP port unless the maintainer explicitly approves the divergence. Propose client-independent features upstream first at [enderneko/InstanceSpellCollector](https://github.com/enderneko/InstanceSpellCollector).

- [ ] This change fixes a bug in the MoP port
- [ ] This change is required for MoP 5.4.8 compatibility
- [ ] This change ports existing upstream behavior
- [ ] This change was discussed with the maintainer before implementation
- [ ] This change is not a port-only custom feature

## Type of change

Please delete options that are not relevant.

- [ ] Bug fix
- [ ] Upstream behavior port
- [ ] MoP compatibility fix
- [ ] Breaking change
- [ ] Repository or documentation maintenance

## How Has This Been Tested

Describe the checks and in-client tests used to verify the change. Include enough detail to reproduce them.

- [ ] Modified Lua files parse with Lua 5.1
- [ ] `luacheck . -q` passes
- [ ] TOC/XML load order and references were verified
- [ ] Compared with the relevant upstream implementation
- [ ] Tested in a MoP 5.4.8 client where applicable

## Checklist

- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review
- [ ] I have explained hard-to-understand compatibility decisions
- [ ] I have updated documentation or changelog entries when required
- [ ] My changes generate no new warnings
- [ ] Original attribution and author metadata remain intact
- [ ] No bundled library or generated data was changed unnecessarily

<!-- Add any remaining work to the checklist above. -->
