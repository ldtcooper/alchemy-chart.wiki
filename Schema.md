# Schema

## users
| Column Name | Data Type | Details |
| :---------: | :-------: | :-----: |
| id | integer | not null, primary key |
| username | string | not null, unique, indexed |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

***

## datasets
| Column Name | Data Type | Details |
| :---------: | :-------: | :-----: |
| owner_id | integer | not null, foreign key, indexed |
| dataset_name | string | not null, unique for user, indexed |
| data_type | string | not null; can only be TSV, CSV, or JSON |
| data_text | jsonb | not_null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

**NB:** data_text is where the actual data is stored

***

## charts
| Column Name | Data Type | Details |
| :---------: | :-------: | :-----: |
| owner_id | integer | not null, foreign key, indexed |
| dataset_id | integer | not null, foreign key, indexed |
| chart_type | string | not null, can only be circle, bar, line, etc. |
| chart_sort | string | not null, can only be y-asc, y-desc, x-asc, or y-desc |
| created_at | datetime | not null |
| updated_at | datetime | not null |

***

## shares
| Column Name | Data Type | Details |
| :---------: | :-------: | :-----: |
| chart_id | integer | not null, foreign key, indexed |
| sharee_id | integer | not_null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

**NB:** sharee_id is the user with whom the chart has been shared
