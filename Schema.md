## Users
| Column Name  | Data Type |   Notes |
| ------------- | ------------- |------------- |
| id  | integer  |
| username  | string  |
| password_digest | string |
| session_token | string |
| name  | string  |
| image_url | string | optional
| bio | text| optional
| lat | float |
| lon| float|

## Groups
| Column Name  | Data Type | 
| ------------- | ------------- | 
| id  | integer  |
| name  | string  |
| image_url | string |optional
| bio | text|
| lat  | float  |
| lon  | float  |

## Group Members
| Column Name  | Data Type |   Notes |
| ------------- | ------------- |  ------------- |
| id  | integer |
| group_id  | integer |foreign key
| user_id | integer |foreign key

## Events
| Column Name  | Data Type |    Notes |
| ------------- | ------------- |  ------------- |
| id  | integer  |
| name | string  |
| image_url | string |optional
| description | text| 
| group_id  | integer | foreign key |
| user_id | integer | foreign key |
| start_time  | timestamp |

## Event Atendees
| Column Name  | Data Type |   Notes |
| ------------- | ------------- | ------------- |
| id  | integer  |
| event_id  | integer  |foreign key
| user_id  | integer |foreign key

## Interests
| Column Name  | Data Type |  
| ------------- | ------------- | 
| id  | int  |
| name  | string  |

## User Interests
| Column Name  | Data Type |   Notes |
| ------------- | ------------- |  ------------- |
| id  | integer  |
| user_id  | integer  |foreign key
| interest_id  | integer  |foreign key

## Group Interests
| Column Name  | Data Type |  Notes |
| ------------- | ------------- | ------------- |
| id  | integer  |
| group_id  | integer  | foreign key
| interest_id  | integer  | foreign key