- 모임 생성
    
    **Request**
    
    ```json
    POST /api/groups
    Content-Type: application/json
    
    {
    	"name" : "모두 모여라 회의",
    	"categoryId" : 1,
    	"duration" : {
    		"start" : "2022-07-01",
    		"end" : "2022-07-01"
    	},
    	"schedules" : [
    		{
    			"date" : "2022-07-01",
    			"startTime" : "13:00",
    			"endTime" : "15:00"
    		}
    	],
    	"deadline" : "2022-06-30 23:59",
    	"location" : "루터회관 1층",
    	"description" : "팀프로젝트 진행"
    }
    ```
    
    **Response**
    
    ```json
    HTTP/1.1 201 Created
    Location: /api/groups/1
    ```
    
- 모임 단일 조회
    
    **Request**
    
    ```json
    GET /api/groups/{groupId}
    ```
    
    **Response**
    
    ```json
    HTTP/1.1 200 ok
    Content-Type: application/json
    
    {
    	"name" : "모두 모여라 회의",
    	"host" : {
    		"id" : 1,
    	  "name" : "방장"
      },
    	"categoryId" : 1,
    	"duration" : {
    		"start" : "2022-07-01",
    		"end" : "2022-07-01"
    	},
    	"schedules" : [
    		{
    			"id" : 1,
    			"date" : "2022-07-01",
    			"startTime" : "13:00",
    			"endTime" : "15:00"
    		}
    	],
    	"deadline" : "2022-06-30 23:59",
    	"location" : "루터회관 1층",
    	"description" : "팀프로젝트 진행"
    }
    
    ```
    
- 모임 목록 조회
    
    **Request**
    
    ```json
    GET /api/groups
    ```
    
    **Response**
    
    ```json
    HTTP/1.1 200 ok
    Content-Type: application/json
    
    {
    	"groups" : [	
    		{
    			"id" : 1,
    			"name" : "모두 모여라 회의",
    			"host" : {
    				"id" : 1,
    			  "name" : "방장"
    		  },
    			"categoryId" : 1,
    			"deadline" : "2022-06-30 23:59"
    		},
    		{
    			"id" : 2,
    			...
    		},
    		...
    	]
    }
    ```
    
- 모임 수정
    
    **Request**
    
    ```json
    PUT /api/groups/{groupId}
    Content-Type: application/json
    
    {
    	"name" : "모두 모여라 회의",
    	"categoryId" : 1,
    	"duration" : {
    		"start" : "2022-07-01",
    		"end" : "2022-07-02"
    	},
    	"schedules" : [
    		{
    			"id" : -1,
    			"date" : "2022-07-01",
    			"startTime" : "13:00",
    			"endTime" : "15:00"
    		},
    		{
    			"id" : 1,
    			"date" : "2022-07-02",
    			"startTime" : "15:00",
    			"endTime" : "17:00"
    		}
    	],
    	"deadline" : "2022-06-30 23:59",
    	"location" : "루터회관 1층",
    	"description" : "팀프로젝트 진행"
    }
    ```
    
    **Response**
    
    ```json
    HTTP/1.1 200 ok
    ```
    
- 모임 삭제
    
    **Request**
    
    ```json
    DELETE /api/groups/{groupId}
    ```
    
    **Response**
    
    ```json
    HTTP/1.1 204 no-content
    ```