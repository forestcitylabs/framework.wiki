The Forest City Labs Framework versions follow strict [semantic versioning](https://semver.org/) guidelines and are released on a predictable schedule with set maintenance windows so that our users can effectively plan their use and adoption of new versions.

There are _two_ phases of support for every minor release, full support and maintenance support. During the **full support** phase both bug and security issues will be patched, during the **maintenance support** phase only security issues will be patched. Full support will always be offered on the latest minor version, when a new minor version is released the previous version will remain on maintenance support until the next minor version after that.

A new major version will release every 12 months and a new minor version every 3 months. Once a new major version is released there will be no more minor versions released under the previous major version. For the final minor release of a major version an additional 3 months of maintenance support is provided.

```mermaid
---
displayMode: compact
---
gantt
    title Release Schedule
    section 1.0
        1.0 Full Support: crit, 10fs, 2024-06-01, 90d
        1.0 Maintenance Support: 10ms, after 10fs, 90d
    section 1.1
        1.1 Full Support: crit, 11fs, after 10fs, 90d
        1.1 Maintenance Support: 11ms, after 11fs, 90d
    section 1.2
        1.2 Full Support: crit, 12fs, after 11fs, 90d
        1.2 Maintenance Support: 12ms, after 12fs, 90d
    section 1.3
        1.3 Full Support: crit, 13fs, after 12fs, 90d
        1.3 Maintenance Support: 13ms, after 13fs, 180d
    section 2.0
        2.0 Full Support: crit, 20fs, after 13fs, 90d
        2.0 Maintenance Support: 20ms, after 20fs, 90d
    section 2.1
        2.1 Full Support: crit, 21fs, after 20fs, 90d
        2.1 Maintenance Support: 21ms, after 21fs, 90d
    section 2.2
        2.2 Full Support: crit, 22fs, after 21fs, 90d
        2.2 Maintenance Support: 22ms, after 22fs, 90d
    section 2.3
        2.3 Full Support: crit, 23fs, after 22fs, 90d
        2.3 Maintenance Support: 23ms, after 23fs, 180d
```