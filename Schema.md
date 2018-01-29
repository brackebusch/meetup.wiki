## Schema

## Users
| Column Name  | Data Type |
| ------------- | ------------- |
| id  | integer  |
| username  | string  |
| password_digest | string |
| session_token | string |
| name  | string  |
| photo | string |
| bio | text|
| lat | float |
| lon| float|

## Groups
| Column Name  | Data Type | 
| ------------- | ------------- | 
| id  | integer  |
| name  | string  |
| photo | string |
| bio | text|
| lat  | int  |
| lon  | int  |

## Group Members
| Column Name  | Data Type | 
| ------------- | ------------- | 
| id  | integer |
| group_id  | integer |
| user_id | integer |

## Events
| Column Name  | Data Type |  
| ------------- | ------------- | 
| id  | integer  |
| event_name | string  |
| photo | string |
| description | text| 
| group_id  | integer | event belongs to this group |
| user_id | integer | event creator/host |
| start_time  | timestamp |

## Event Atendees
| Column Name  | Data Type | 
| ------------- | ------------- |
| id  | integer  |
| event_id  | integer  |
| user_id  | integer |

## Interests
| Column Name  | Data Type |  
| ------------- | ------------- | 
| id  | int  |
| name  | string  |

## User Interests
| Column Name  | Data Type | 
| ------------- | ------------- | 
| id  | integer  |
| user_id  | integer  |
| interest_id  | integer  |

## Group Interests
| Column Name  | Data Type |  
| ------------- | ------------- | 
| id  | integer  |
| group_id  | integer  |
| interest_id  | integer  |