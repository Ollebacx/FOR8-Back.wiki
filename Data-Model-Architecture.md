# Data Model

## Users                    

| KEY         | TYPE     |             
| ----------- | -------- |            
| username    | String   | 
| password    | String   | 
| email       | String   | 
| created_at  | Date     |

## Exercises

| KEY           | TYPE     | INFO    |
| ------------- | -------- | --------|
| name          | String   |                                                |
| description   | String   |  |
| category      | String   | Enum [Shoulders, Legs, Arms, Back, Chest, Abs] |
| photo_url      | String  | |


## Workouts

| KEY          | TYPE                    | 
| ------------ | ----------------------- | 
| name         | String                  | 
| user         | ref: User               | 
| is_template  | Boolean                 |
| rounds       | Num                     |  
| exercises    | [ref: Exercise ]        |
| created_at   | Date                    |  

## WorkoutsLog

| KEY          | TYPE                    | 
| ------------ | ----------------------- | 
| user         | ref: User               |
| workout      | ref: Workout            | 
| rounds       | Num                     |  
| created_at   | Date                    | 
| name         | String                  | 
| exercises    | [ref: Exercise ]        | 

