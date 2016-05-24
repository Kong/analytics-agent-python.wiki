These configurations will work for any WSGI application such as, Flask and Pyramid.

| Property | Value | Default |
|----------|-------|---------|
| serviceToken | Galileo service token. | required |
| environment | Galileo environment name. | `null` |
| connection_timeout | Connection HTTP send timeout. | `30` |
| retry_count | Number of attempts to make before failing. | `0` |
| host | Galileo collector host. | `"collector.galileo.mashape.com"` |
| port | Galileo collector port. | `443` |
