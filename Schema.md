## `users`

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, unique |
| `promo_code`      | boolean      |   optional |
| `email`      | string      |   not null, unique |
| `tier1`      | integer | not null, foreign_key |
| `tier2`      | integer | not null, foreign_key |
| `tier3`      | integer | not null, foreign_key |
| `tier4`      | integer | not null, foreign_key |
| `tier5`      | integer | not null, foreign_key |
| `tier6`      | integer | not null, foreign_key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

* all `tier` references `players` table

## `players`

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name` | string      |    not null |
| `odds` | integer      |    not null |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

