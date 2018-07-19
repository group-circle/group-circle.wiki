## 1. /posts/sample
- 적당량의 더미데이터를 넣을 수 있음
- 실제 서비스에선 호출하면 안됨

## 2. /posts
- 게시글 목록 호출 API
~~~json
{
"list": {
"9005667235459443": {
"category": 23,
"createdAt": 1532019281548,
"url": "http://www.daum.com"
},
"9005667235459447": {
"category": 22,
"createdAt": 1532019281544,
"url": "http://www.daum.com"
}
},
"lastKey": null
}
~~~

- list 안에 게시글이 내려옴(최대 20개). 더보기 방식으로 lastKey 파라미터를 넘겨 호출 가능

ex) <br>
/posts?category=0&lastKey=9005667235459443       -- 더보기 방식 호출 <br>
/posts?category=0                                -- 최초 호출

카테고리는 필수 파라미터이고 lastKey는 없는 경우 가장 최신글부터 반환함 <br>
카테고리 정보는 [여기](https://github.com/group-circle/group-circle/blob/master/src/Category.js) 에서 확인가능
