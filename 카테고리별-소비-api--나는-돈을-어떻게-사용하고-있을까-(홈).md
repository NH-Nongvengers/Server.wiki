| 메소드 | 경로                  | 설명       | 담당       |
| ------ | --------------------- | ------- | -------- |
| GET    | /api/plan/category | 카테고리별 소비 api| 최영훈 |

<br/>

## 📱 관련 뷰

<img width="150" alt="스크린샷 2020-12-12 오후 7 50 45" src="https://images.velog.io/images/dudgns3tp/post/fd9e4ba7-8201-43cd-b0cf-8a6b6d091706/image.png">


<br/><br/>
## Request
### 🐷 Request Header
```json
Content-Type: application/json
```


<br/><br/>

## Response

### ⭕️ Success

``` json
{
    "status": 200,
    "success": true,
    "message": "카테고리별 소비 현황 조회 성공",
    "data": [
        {
            "categoryIdx": 1,
            "budget": 200000,
            "balance": 174000,
            "categoryName": "식비",
            "percent": 87
        },
        {
            "categoryIdx": 2,
            "budget": 300000,
            "balance": 198300,
            "categoryName": "쇼핑",
            "percent": 66.10000000000001
        },
        {
            "categoryIdx": 3,
            "budget": 100000,
            "balance": 0,
            "categoryName": "생활",
            "percent": 0
        },
        {
            "categoryIdx": 4,
            "budget": 50000,
            "balance": 17100,
            "categoryName": "술",
            "percent": 34.2
        },
        {
            "categoryIdx": 5,
            "budget": 50000,
            "balance": -300000,
            "categoryName": "미용",
            "percent": 700
        },
        {
            "categoryIdx": 6,
            "budget": 100000,
            "balance": 84600,
            "categoryName": "카페",
            "percent": 84.6
        },
        {
            "categoryIdx": 7,
            "budget": 100000,
            "balance": 0,
            "categoryName": "여행",
            "percent": 0
        },
        {
            "categoryIdx": 8,
            "budget": 100000,
            "balance": 2000,
            "categoryName": "통신",
            "percent": 2
        }
    ]
}
```

- categoryIdx: 카테고리 번호, (INTEGER)
- budgent: 카테고리별 예산, (INTEGER)
- balance: 남은 예산, (INTEGER)
- categoryName: 카테고리 이름, (STRING)
- percent: 퍼센트 (INTEGER)


### ❌ Fail

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류"
}
```

<br/><br/>