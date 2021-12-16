[WIP]

| Component                           | CPU shares | RAM   | Disk usage | Additional comments              |
|-------------------------------------|------------|-------|------------|----------------------------------|
| Translation website                 |            |       |            |                                  |
| Web translation proxy               |            |       |            |                                  |
| Translation API                     |            |       |            |                                  |
| Translation system service          |            |       |            |                                  |
| Translation worker                  | 8-16       | 6 GB  |            | RAM usage depends on exact model |
| Domain detection worker             | 4-8        | 4 GB  |            | RAM usage depends on exact model |
| File translation service            |            |       |            |                                  |
| File translation worker             |            |       |            |                                  |
| Grammatical error correction API    |            |       |            |                                  |
| Grammatical error correction worker | 8-16       | 6 GB  |            |                                  |
| Automatic speech recognition API    |            |       |            |                                  |
| Automatic speech recognition worker | 4          | 16 GB |            |                                  |