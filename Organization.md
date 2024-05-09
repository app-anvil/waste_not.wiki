
# Issues

## Labels

Labels are named like `<category> • <name>` where `<category>` is one of the following:

- `c` for _component_: the part of the software that is concerned by the issue.
- `k` for _kind_: the kind of the issue (e.g., bug, feature).
- `m` for _miscellaneous_: labels that do not fit in any other category.
- `o` for _origin_: the origin of the issue (e.g., feedback, dev).
- `p` for _product_: the product that is concerned by the issue. If the repository contains a single product, this category is not used.
- `r` for _resolution_: the resolution of the issue (e.g., invalid, duplicate).
- `t` for _topic_: the topic of the issue (e.g., security, performance).

__We always assign a label of the `k` category__. Usually one, but sometimes an
issue can have multiple labels of `k` category, e.g., an issue is opened as
something is not working > `k • bug`, but the bug requires a fix to be
implemented > assign also `k • fix` label.

## Projects

We use Github projects to organize the work.

When an issue is opened, it is assigned to a project and we should fill two
properties:

- _score_: the score of the issue, which is how long it will take to complete the task.

- _priority_: the priority of the issue, which is the urgency of the issue. The
  priority is used to prioritize the issues.
