# Announcement Inboxes

Daily filtered inboxes of announcements relevant to each topic, synced from `garysassano/news-archive` through `news/filters.yaml` by the archive's shared [inbox workflow](https://github.com/garysassano/news-archive/tree/main/inbox). Each inbox names its archive sources and the topic docs whose cited URLs mark a post as documented.

| Inbox                                     | Sources                                               | Topic                       |
| ----------------------------------------- | ----------------------------------------------------- | --------------------------- |
| [Cargo & Rust releases](cargo-caching.md) | `cargo-changelog`, `rust-releases`                    | cargo-cache                 |
| [Rust Blog](rust-blog.md)                 | `rust-blog`                                           | cargo-cache                 |
| [RunsOn releases](runs-on.md)             | `runs-on-releases`, `runs-on-action-releases` (2025+) | github-actions, cargo-cache |
| [GitHub Actions](github-actions.md)       | `github-changelog` (2025+)                            | github-actions              |

Status markers: `🆕` untriaged, `👀` watching or preview, `✅` documented in the topic, `➖` not applicable or superseded by a later entry.

With `garysassano/news-archive` checked out next to this repository, run `../news-archive/inbox/update.sh --news-dir news` to update the inboxes locally (add `--explain <inbox>` to list matches without editing) and `../news-archive/inbox/check.sh --news-dir news` to validate the tables.
