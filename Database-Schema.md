### Users
| column_name  | Data_type  | Details  |   |   |
|---|---|---|---|---|
| `id`  |  integer | not_null, primary_key |   |   |
| `username` |  string | not_null, indexed, unique  |   |   |
| `password digest` |  string | not_null  |   |   |
| `session_token` |  string | not_null,indexed  |   |   |