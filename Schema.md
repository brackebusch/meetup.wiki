## Schema

## Users
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| id  | integer  |
| username  | string  |
| password_digest | string |
| session_token | string |
| name  | string  |
| photo | string |
| location | string |
| bio | text|
| lat | float |
| lon| float|
| created_at | datetime |
| updated_at | datetime |

## Groups
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| id  | integer  |
| name  | string  |
| lat  | int  |
| lon  | int  |

## Group Members
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| group_id  | integer |
| user_id | integer |

## Events
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

## Event Atendees
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| event_id  | user_id  |

## Interests
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| id  | int  |
| name  | string  |

## User Interests
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| id  | integer  |
| user_id  | integer  |
| interest_id  | integer  |

## Group Interests
| Column Name  | Data Type |  Details |
| ------------- | ------------- | ------------- |
| id  | integer  |
| group_id  | integer  |
| interest_id  | integer  |