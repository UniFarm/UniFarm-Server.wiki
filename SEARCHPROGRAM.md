## 검색	

| 메소드 | 경로                        | 짧은 설명     |
| ------ | --------------------------- | ------------- |
| GET    | /searches?keyword={keyword} | 프로그램 검색 |

### 요청 헤더

```
Content-Type : application/json,
```

### 요청 파라미터

| 파라미터 명 | 파라미터 값 예시 |
| ----------- | ---------------- |
| keyword     | 전북             |

### 응답 바디

#### 검색 성공

```
{
    "status": 200,
    "message": "검색 성공",
    "data": {
        "program": {
            "programIdx": 2,
            "title": "익산시 농기계 수리 농활",
            "body": "“대학생 맥가이버들 모여라”\r\n다가오는 수확의 계절, 가을을 맞아 익산시농민회는 요즘 한참 분주합니다. 농가마다 고장 난 경운기와 트랙터를 수리해야 하기 때문인데요. 복잡한 기계를 하루 빨리 수리하기에는 기술자가 부족해 마음이 다급해진 농민들은 수확의 시기가 늦어지기만 바라며 발만 동동 구르고 있습니다.\r\n이런 익산시 농민 어르신들의 고민을 우리 유니팜이 그냥 지나칠 순 없겠죠? 대학에서 배운 공학 지식을 바탕으로 경운기, 트랙터 등의 농기계를 수리를 보조하고 노후화된 농가의 전기배선 시설 등을 고칠 공학도들을 기다립니다.\r\n",
            "thumbnail": "https://project-youngwoo.s3.ap-northeast-2.amazonaws.com/program_02.jpg",
            "address": "익산시",
            "target": "전기/기계 등 기계 수리에 관심있는 대학생",
            "regiNumber": 0,
            "maxNumber": "50명 (단체 신청 가능)",
            "viewCount": 0,
            "cost": "10,000원 (NH여행보험 포함)",
            "ask": "전북 익산시청 / 익산시농민회",
            "reward": "VMS 10시간"
        },
        "keywordProgram": [
            {
                "keywordIdx": 26,
                "info": "기계공학"
            },
            {
                "keywordIdx": 27,
                "info": "전기공학"
            },
            {
                "keywordIdx": 28,
                "info": "공대생"
            },
            {
                "keywordIdx": 29,
                "info": "원광대"
            },
            {
                "keywordIdx": 30,
                "info": "전북"
            }
        ]
    }
}
```

#### 검색 실패

```
{
    "status": 404,
    "message": "검색 실패",
    "data": null
}
```