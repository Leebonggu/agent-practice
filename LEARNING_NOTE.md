# AI Tool Calling 학습 노트

> 이 문서는 학습하면서 계속 업데이트됩니다.

---

## 정리 프롬프트 (문서 업데이트 시 사용)

```
지금까지 학습내용 정리해서 문서화해줘.
2파트로 해줘: 전체 요약파트 / 세부내용 파트
내용은 초보자도 이해하기 쉽게 정리바람.
```

---

# Part 1. 전체 요약

## Tool Calling이 뭐야?

**AI한테 "도구"를 쥐어주는 것!**

AI(GPT)는 똑똑하지만, 실시간 날씨나 주식 가격 같은 건 모른다.
그래서 우리가 "도구(함수)"를 만들어주면, AI가 필요할 때 그 도구를 사용한다.

### 비유

```
너: "서울 날씨 어때?"
AI: "나도 모르니까 get_weather 함수 실행해줘!"
컴퓨터: get_weather("서울") 실행 → "맑음, 15도"
AI: "서울은 맑고 15도래요~"
```

### 핵심 흐름 (3단계)

```
1. 사용자가 질문한다
2. AI가 "이 함수 실행해줘" 라고 요청한다 (tool_calls)
3. 함수 결과를 AI에게 돌려주면, AI가 예쁘게 대답한다
```

---

# Part 2. 세부 내용

## 2-1. OpenAI API 응답 구조

```python
response = client.chat.completions.create(...)
message = response.choices[0].message
```

| 속성 | 설명 |
|------|------|
| `message.content` | 일반 텍스트 응답 (tool 호출 시 `None`) |
| `message.tool_calls` | 함수 호출 정보 리스트 (일반 응답 시 `None`) |

**중요:** tools를 사용할 때 AI가 함수를 호출하면 `content`는 `None`이 된다!

## 2-2. Tool 정의하기

```python
TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",           # 함수 이름
            "description": "날씨를 조회한다",  # AI가 이걸 보고 언제 쓸지 판단
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "도시 이름"
                    },
                },
                "required": ["city"]          # 필수 파라미터
            }
        }
    }
]
```

## 2-3. Tool Call 처리 코드

```python
def call_ai():
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        tools=TOOLS,
    )
    message = response.choices[0].message

    # Case 1: AI가 함수 호출을 요청한 경우
    if message.tool_calls:
        messages.append(message)  # assistant 메시지 추가

        for tool_call in message.tool_calls:
            func_name = tool_call.function.name
            func_args = json.loads(tool_call.function.arguments)

            # 함수 실행
            result = AVAILABLE_FUNCTIONS[func_name](**func_args)

            # 결과를 messages에 추가
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result
            })

        # 다시 AI 호출 (결과를 바탕으로 최종 응답)
        call_ai()

    # Case 2: 일반 텍스트 응답인 경우
    elif message.content:
        print("LLM says: " + message.content)
```

## 2-4. Messages 흐름 예시

```
1. user: "서울 날씨 알려줘"
2. assistant: (tool_calls: get_weather)
3. tool: "서울: 맑음, 15도"
4. assistant: "서울의 날씨는 맑고 기온은 15도입니다!"
```

## 2-5. 자주 하는 실수

| 실수 | 원인 | 해결 |
|------|------|------|
| `TypeError: NoneType` | tool 호출 시 `content`가 `None`인데 그대로 사용 | `message.tool_calls` 먼저 체크 |
| 함수가 실행 안 됨 | `AVAILABLE_FUNCTIONS`에 등록 안 함 | 딕셔너리에 함수 등록 |
| AI가 결과를 모름 | tool 결과를 messages에 안 넣음 | `role: "tool"`로 추가 |

---

# 학습 기록

| 날짜 | 주제 | 상태 |
|------|------|------|
| 2025-01-16 | Tool Calling 기초 | 완료 |

---
