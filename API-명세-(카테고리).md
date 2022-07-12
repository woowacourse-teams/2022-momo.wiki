- 카테고리 정보 조회
    
    **Request**
    
    ```json
    GET /api/categories
    ```
    
    **Response**
    
    ```json
    HTTP/1.1 200 ok
    Content-Type: application/json
    
    {
    	[
    		{
    			"id": 1
    			"name": "스터디"
    		},
    		{
    			"id": 2
    			"name": "모각코"
    		},
    		{
    			"id": 3
    			"name": "식사"
    		},
    		{
    			"id": 4
    			"name": "카페"
    		},
    		...
    	]
    }
    ```