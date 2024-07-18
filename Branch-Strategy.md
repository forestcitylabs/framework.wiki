The "main" branch for this repository is the next y-stream release, for example if the current release is 1.0.3 then the "main" branch is `v1.1`.

The current "main" branch should be periodically merged into the next x-stream, for example `v1.1` should be merged into `v2.0` periodically to keep it up to date.

Removals can be branched from and merged directly into the upcoming x-stream branch once the deprecation is merged into the upcoming y-stream branch.

When a new y-stream is released the next y-stream is branched from that y-stream and marked as the "default" branch. Any security issues are branched from the current y-stream and cherry-picked into the prior y-stream.