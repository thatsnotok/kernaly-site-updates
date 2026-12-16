# Kernaly site updates

Reviewed website changes for [octane.kz.ci](https://octane.kz.ci/). The original site name stays unchanged.

This is an update repository, not a copy of the running server. Upstream is [TIRMYY/Kernaly](https://github.com/TIRMYY/kernaly), forked from [essentialsasset/void](https://github.com/essentialsasset/void). See the included MIT license.

## Update format

Each JSON file in `changes/` describes a literal replacement in an explicitly approved website file. Include the exact old and new strings so a reviewer can check the diff. The publisher checks that the old string occurs exactly once or that the change is already applied; anything else stops without writing.

The host downloads the reviewed release data. A commit to GitHub does not execute code or deploy anything on the host. Keep account data, keys, tunnel credentials, logs, backups, proprietary assets, and host configuration out of this repository.
