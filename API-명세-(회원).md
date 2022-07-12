- 로그인
    
    **Request**
    
    ```json
    POST /api/auth/login
    Content-Type: application/json
    
    {
    	"email": "woowa@woowahan.com",
    	"password": "1q2w3e!!"
    }
    ```
    
    **Response**
    
    ```json
    200 ok
    
    {
    	"accessToken": {token}
    }
    ```
    
- 회원가입
    
    **Request**
    
    ```json
    POST /api/members
    
    {
    	"email": "woowa@woowahan.com",
    	"password": "1q2w3e!!",
    	"nickname": "모모"
    }
    ```
    
    **Response**
    
    ```json
    201 created
    ```
    
- 회원정보 수정
    
    **Request**
    
    ```json
    PUT /api/members
    Authorization: "Bearer {accessToken}"
    
    {
    	"password": "1q2w3e!!",
    	"nickname": "모모"
    
    }
    ```
    
    - password와 다른 정보를 분리
    
    **Response**
    
    ```json
    200 OK
    ```
    
- 비밀번호 확인
    
    **Request**
    
    ```json
    PUT /api/members
    Authorization: "Bearer {accessToken}"
    
    {
    	"password": "1q2w3e!!",
    }
    ```
    
    **Response**
    
    ```json
    200 OK
    ```
    
- 회원 탈퇴
    - 고민사항
        
        (정보를 일정 기간 보관할 것인가? 아니면 바로 삭제할 것인가)
        
        (보관합시다 30일동안)
        
        (좋습니다.)
        
    
    **Request**
    
    ```json
    DELETE /api/members
    Authorization: "Bearer {accessToken}"
    ```
    
    - Todo: 비밀번호 입력 받아서 회원을 탈퇴해야 하지 않을까?
    
    **Response**
    
    ```json
    204 no content
    ```
    
- 회원정보 조회
    
    **Request**
    
    ```json
    Get /api/members
    Authorization: "Bearer {accessToken}"
    ```
    
    **Response**
    
    ```json
    200 OK
    
    {
    	"email": "woowa@woowahan.com",
    	"nickname": "모모"
    }
    ```