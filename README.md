# Robust: the main web page

https://srisurya97.github.io, plain HTML without a build and without parts made by others.

| Path | What |
|---|---|
| `index.html` | the main page: all projects, links to the newest releases |
| `RobustBoot-linux/` | the kernel's page |
| `RobustUI/` | the repository [RobustUI-Webpage](https://github.com/srisurya97/RobustUI-Webpage), a git submodule, so that its page keeps its address |
| `img/` | pictures |

The pages of RobustBoot and RobustOS-UbuntuTouch are in their own repositories, in `site/`.

**To change it:** look at the live page first, `git pull`, edit, commit on `main`, push; live after a minute or two. After a change in RobustUI-Webpage:
`git submodule update --remote RobustUI`, commit, push. A changed picture gets a new file name, because browsers keep the old one. After each release: the version's link.
