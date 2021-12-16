| Component                           | Container port | Public endpoint prefix           | Container endpoint |
|-------------------------------------|----------------|----------------------------------|--------------------|
| RabbitMQ                            | 5672           |                                  |                    |
| MySQL                               | 3306           |                                  |                    |
| Translation website                 | 80             | [no prefix]                      | [no prefix]        |
| Web translation proxy               | 80             | /translateproxy                  | /translateproxy    |
| Translation API                     | 80             | /api/translate/text              | /text              |
| Translation system service          | 80             | /api/translate/languageDirection | /languageDirection |
| Translation worker                  | -              |                                  |                    |
| Domain detection worker             | -              |                                  |                    |
| File translation service            | 80             | /api/translate/file              | /file              |
| File translation worker             | -              |                                  |                    |
| Grammatical error correction API    | 80             | /api/grammar                     | [no prefix]        |
| Grammatical error correction worker | -              |                                  |                    |
| Automatic speech recognition API    | 80             | /api/speech-to-text              | [no prefix]        |
| Automatic speech recognition worker | -              |                                  |                    |