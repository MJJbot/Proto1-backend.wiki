# 백엔드 API

## 1. User

#### 1.1. GET `/user`
* **Request Body**  
  `None`
* **Response Body**
  ```json
  {
    "userName": "name of user",
    "userImg": "user img url",
    "channel": "channel url"
  }
  ```

## 2. Dashboard

#### 2.1. GET `/dashboard`
* **Request Body**  
  `None`
* **Response Body**
  ```json
  {
    "userName": "name of user",
    "userImg": "user img url",
    "botEnabled": true
  }
  ```

## 3. BotEnabled

#### 3.1. PUT `/botEnabled`
* **Request Body**
  ```json
  {
    "botEnabled": true
  }
  ```
* **Response Body**
  ```json
  {
    "botEnabled": true
  }
  ```
  > Echo request

## 4. CustomQA
* **Response Body for All Methods**
  ```json
  {
    "userName": "name of user",
    "userImg": "user img url",
    "QAlist": [
      {
        "id": "8qMoXK6I",
        "question": "햄최몇?",
        "command": "!햄최몇",
        "answer": "5개 가능",
        "enabled": true
      }, {
        "id": "aeoi38v",
        "question": "비트코인 탈출각?",
        "command": "!비코",
        "answer": "존-버 가즈아~~",
        "enabled": false
      }
    ]
  }
  ```

#### 4.1. GET `/customQA`
* **Request Body**  
  `None`

#### 4.2. POST `/customQA`
* **Request Body**  
  ```json
  {
    "question": "질문 뭐하지?",
    "command": "!질문뭐",
    "answer": "그걸 내가 아냐",
    "enabled": true
  }
  ```

#### 4.3. PUT `/customQA/:id`
* **Request Body**  
  > Same as POST

#### 4.4. DELETE `/customQA/:id`
* **Request Body**  
  `None`

## 5. PredefinedQA
* **Response Body for All Methods**
  ```json
  {
    "userName": "name of user",
    "userImg": "user img url",
    "CategoryList": [
      {
        "cid": 1,
        "category": "프로필"
      }, {
        "cid": 2,
        "category": "방송 설정"
      }
    ],
    "QAlist": [
      {
        "cid": 1,
        "category": "프로필",
        "qid": 1,
        "type": "이름",
        "question": "이름이 뭐예요?",
        "command": "!이름",
        "answer": "게임 방송하는 무진장이라고 합니다.",
        "enabled": true
      }, {
        "cid": 1,
        "category": "프로필",
        "qid": 2,
        "type": "나이",
        "question": "나이가 어떻게 되세요?",
        "command": "!나이",
        "answer": "",
        "enabled": false
      }, {
        "cid": 2,
        "category": "방송설정",
        "qid": 3,
        "type": "게임",
        "question": "오늘 게임 뭐해요?",
        "command": "!오늘게임",
        "answer": "1부 롤, 2부 하스스톤입니다.",
        "enabled": true
      }
    ]
  }
  ```

  > `CategoryList` contains all categories in PredefinedQA

  > `QAlist` contains all preset questions in PredefinedQA

  > If the user didn't set `answer`, the `answer` value will be empty ("")

  > `qid` is unique in PredefinedQA (independent from `category`)

#### 5.1. GET `/predefinedQA`
* **Request Body**  
  `None`

#### 5.2. PUT `/predefinedQA/:qid`
* **Request Body**  
  ```json
  {
    "answer": "다이아2",
    "enabled": true
  }
  ```

#### 5.3. DELETE `/predefinedQA/:qid`
* **Request Body**  
  `None`

## 6. AutomaticQA
* **Response Body for All Methods**
  ```json
  {
    "userName": "name of user",
    "userImg": "user img url",
    "CategoryList": [
      {
        "cid": 1,
        "category": "게임"
      }, {
        "cid": 2,
        "category": "방송"
      }
    ],
    "QAlist": [
      {
        "cid": 1,
        "category": "게임",
        "qid": 1,
        "type": "롤 티어",
        "question": "롤 티어 몇이에요?",
        "command": "!롤티어",
        "answer": "롤 티어는 {{롤티어}}입니다.",
        "enabled": true,
        "parameter": [
          {
            "token": "{{롤티어}}",
            "caption": "롤 티어로 대체됩니다."
          }
        ]
      }, {
        "cid": 1,
        "category": "게임",
        "qid": 2,
        "type": "하스 덱",
        "question": "하스 덱 뭐예요?",
        "command": "!하스덱",
        "answer": "하스 덱은 {{하스덱}}입니다.",
        "enabled": false,
        "parameter": [
          {
            "token": "{{하스덱}}",
            "caption": "하스 덱으로 대체됩니다."
          }
        ]
      }, {
        "cid": 2,
        "category": "방송",
        "qid": 3,
        "type": "멤버",
        "question": "멤버 누구예요?",
        "command": "!멤버",
        "answer": "멤버 수는 {{멤버수}}이고 목록은 {{멤버목록}}입니다.",
        "enabled": true,
        "parameter": [
          {
            "token": "{{멤버수}}",
            "caption": "멤버 수로 대체됩니다."
          }, {
            "token": "{{멤버목록}}",
            "caption": "멤버 목록으로 대체됩니다."
          }
        ]
      }
    ]
  }
  ```

  > `CategoryList` contains all categories in AutomaticQA

  > `QAlist` contains all preset questions in AutomaticQA

  > `parameter` contains all usable parameters within an AutomaticQA question

  > `qid` is unique in AutomaticQA (independent from `category`)

#### 6.1. GET `/automaticQA`
* **Request Body**  
  `None`

#### 6.2. PUT `/automaticQA/:qid`
* **Request Body**  
  ```json
  {
    "answer": "나의 하스덱은 {{하스덱}}이니라",
    "enabled": true
  }
  ```

#### 6.3. DELETE `/automaticQA/:qid`
* **Request Body**  
  `None`

## 7. RecommendQA
* **Response Body for All Methods**
  ```json
  {
    "userName": "name of user",
    "userImg": "user img url",
    "QAlist": [
      {
        "id" : "ai3jfu",
        "questionRep": "어제 뭐 했어요?",
        "questionList": [
          {
            "name": "나하",
            "question": "어제 뭐 했어요?"
          }, {
            "name": "가바",
            "question": "어제 뭐 함?"
          }, {
            "name": "다라",
            "question": "어제 뭐 했음?"
          }, {
            "name": "마바",
            "question": "어제 어떤거 했어요?"
          }
        ],
        "donationMoney": 391000
      }, {
        "id" : "23fjfu",
        "questionRep": "밥 먹었어요?",
        "questionList": [
          {
            "name": "니이",
            "question": "밥은 묵었나?"
          }, {
            "name": "어얼",
            "question": "식사 했음?"
          }, {
            "name": "구울",
            "question": "식사 하셨음?"
          }
        ],
        "donationMoney": 154000
      }, {
        "id" : "928vawe",
        "questionRep": "다음 일정 뭐예요?",
        "questionList": [
          {
            "name": "가아",
            "question": "일정 어떻게 돼요?"
          }, {
            "name": "나나나",
            "question": "일정 뭐임?"
          }, {
            "name": "다아아",
            "question": "다음 일정 뭐임?"
          }, {
            "name": "랄ㄹㄹ",
            "question": "다음에 뭐함?"
          }
        ],
        "donationMoney": 135000
      }
    ]
  }
  ```

#### 7.1. GET `/RecommendQA`
* **Request Body**  
  `None`

#### 7.2. PUT `/RecommendQA/:id`
* **Request Body**  
  ```json
  {
    "command": "!어제",
    "answer": "어제 놀이공원 갔어",
    "use": true
  }
  ```

#### 7.3. DELETE `/RecommendQA/:id`
* **Request Body**  
  `None`

#### 7.4. POST  `/RecommendQA` for DEBUG  
> Debug API for put dummy RecommendQA data to DB
* **Request Body**  
  ```json
  {
    "uid": 187773904,
    "id" : "23fjfu",
    "questionRep": "밥 먹었어요?",
    "questionList": [
      {
        "name": "니이",
        "question": "밥은 묵었나?"
      }, {
        "name": "어얼",
        "question": "식사 했음?"
      }, {
        "name": "구울",
        "question": "식사 하셨음?"
      }
    ],
    "donationMoney": 154000
  }
  ```

  > `uid` should match with current user

  > `id` should unique for all RecommendQAs