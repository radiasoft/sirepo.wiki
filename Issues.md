GitHub Issues are used as the primary project management tool within
the software group.

### Background

We [release Sirepo weekly](https://github.com/radiasoft/devops/wiki/ReleaseProcedure).
All branches are merged and deleted with pull requests (PR).
We do not support old releases. Therefore, we do not have
to deal with "hot fixes" and the like. This allows us to use Issues simply.

Programmers pick an Issue, develop in a branch based on the Issue,
get it working (mostly :), create a PR, the PR is merged, alpha is built,
and then pushed to beta and prod.

### Review

An issue is created. A software team member reviews the issue.
Make sure the title makes sense and including any clarifying text in a
comment.

Ensure the title describes the Issue well and is not too long. Often users will write
something like "A problem with sirepo.com", which is not a good
description. Do not prefix the title with a sim code or other
category. Use a Label for that.

### Labels

At least one label must be added.

Add [customer](https://github.com/radiasoft/sirepo/labels/customer)
for paying customers or [user](https://github.com/radiasoft/sirepo/labels/user)
for anybody not within RadiaSoft. We don't label the issue if it comes
from within the team.

Add [cebaf](https://github.com/radiasoft/sirepo/labels/cebaf),
[controls](https://github.com/radiasoft/sirepo/labels/controls),
[elegant](https://github.com/radiasoft/sirepo/labels/elegant),
[flash](https://github.com/radiasoft/sirepo/labels/flash),
[genesis](https://github.com/radiasoft/sirepo/labels/genesis),
[jspec](https://github.com/radiasoft/sirepo/labels/jspec),
[jupyter](https://github.com/radiasoft/sirepo/labels/jupyter),
[madx](https://github.com/radiasoft/sirepo/labels/madx),
[ml](https://github.com/radiasoft/sirepo/labels/ml),
[nuline](https://github.com/radiasoft/sirepo/labels/nuline),
[opal](https://github.com/radiasoft/sirepo/labels/opal),
[radia](https://github.com/radiasoft/sirepo/labels/radia),
[raydata](https://github.com/radiasoft/sirepo/labels/raydata),
[shadow](https://github.com/radiasoft/sirepo/labels/shadow),
[silas](https://github.com/radiasoft/sirepo/labels/silas),
[srw](https://github.com/radiasoft/sirepo/labels/srw),
[synergia](https://github.com/radiasoft/sirepo/labels/synergia),
[warppba](https://github.com/radiasoft/sirepo/labels/warppba),
[warpvnd](https://github.com/radiasoft/sirepo/labels/warpvnd),
etc. if it is directly related to a sim code.

Add the following labels as appropriate:

- [devops](https://github.com/radiasoft/sirepo/labels/devops) -
  modification required to the configuration of the service
  (sirepo.com or the staging sites).
- [doc](https://github.com/radiasoft/sirepo/labels/doc) - documentation change
- [question](https://github.com/radiasoft/sirepo/labels/question) -
  clarification, suggestion, etc.
- [sw](https://github.com/radiasoft/sirepo/labels/source) -
  change to the application source.
- [test](https://github.com/radiasoft/sirepo/labels/test) -
  something related to testing

If you understand where in the software the problem lies, add one or
more of:

- [auth](https://github.com/radiasoft/sirepo/labels/auth) - login,
  authentication, authorization, roles, etc.
- [lib](https://github.com/radiasoft/sirepo/labels/lib) - sirepo.lib
- [ngui](https://github.com/radiasoft/sirepo/labels/ngui) - next
  generation user interface
- [server](https://github.com/radiasoft/sirepo/labels/server) -
  sirepo.server, APIs, and helper modules.
- [simcode](https://github.com/radiasoft/sirepo/labels/simcode) -
  sirepo.template, sim_data, sim_api, etc
- [simdb](https://github.com/radiasoft/sirepo/labels/simdb) -
  simulation_db or the schema.
- [ui](https://github.com/radiasoft/sirepo/labels/ui) - user interface
  (javascript, css & html)
- [supervisor](https://github.com/radiasoft/sirepo/labels/supervisor) -
  job supervisor, agents, and cmd


### Milestones

If an issue is associated with a project, assign it to a
milestone named after that project.
[support](https://github.com/radiasoft/sirepo/labels/support)
is used for changes that can't be applied to a particular project.

Current projects (milestones):
[blicon](https://github.com/radiasoft/sirepo/labels/blicon),
[fastfelo](https://github.com/radiasoft/sirepo/labels/fastfelo),
[flashcap](https://github.com/radiasoft/sirepo/labels/flashcap),
[mpmd](https://github.com/radiasoft/sirepo/labels/mpmd),
[nuline](https://github.com/radiasoft/sirepo/labels/nuline),
[raydata](https://github.com/radiasoft/sirepo/labels/raydata),
[webcon](https://github.com/radiasoft/sirepo/labels/webcon)


### Assignees

Issues which are actively being worked on should be assigned to one or
more developers. Otherwise, no one is assigned. This ensures we know
who is working on what. An assignee bills the appropriate project
(milestone) so a project should never be assigned that doesn't have a
milestone.

### Pull Requests

These are merged quickly. We should not have a backlog of PRs.
