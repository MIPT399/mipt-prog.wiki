# API
Все объекты возвращаются в JSON формате 
https://docs.python.org/3/library/json.html  
`join :: String -> Response`  
`getField :: [Player]`  
`moveUnit :: Action -> Response`  
`attack :: Action -> Response`  

`Action = {“owner”:string, “id”:string, “position”:Point}`  
`Response = {“result”:Bool, “cause”:string}`  
`Player = {“name”:String, “base”:{“health”:Integer, “position”:Point}, “units”:[Unit]}`  
`Unit = {“id”:string, “position”:Point, “health”:Integer}`  
`Point = {“x”:Integer, “y”:Integer}`  
