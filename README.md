# buan-tour
디어메이트 부안 기록여행 가이드

## 여행 길잡이 챗봇(감돌이)

- 화면 오른쪽 아래 캐릭터를 누르면 장소·일정·코스를 찾아 줍니다.
- 자주 찾는 질문 버튼과 단어 검색은 AI 없이 페이지 안에서 동작합니다(비용 없음).
- 자유 질문은 `netlify/functions/chat.mts`(주소 `/api/chat`)를 거쳐 OpenAI API로 답합니다. 연결이 안 되면 페이지 검색 결과로 대신 안내합니다.

### Netlify 환경변수 (Site configuration → Environment variables)

| 이름 | 필수 | 설명 |
|---|---|---|
| `OPENAI_API_KEY` | 예 | OpenAI API 키. **Secret**으로 표시하고 Scope에 **Functions**를 포함합니다. 코드나 저장소에는 넣지 않습니다. |
| `OPENAI_MODEL` | 아니오 | 기본값 `gpt-6.2-sol` |
| `OPENAI_REASONING_EFFORT` | 아니오 | 기본값 `minimal`. 모델이 지원하지 않으면 자동으로 빼고 다시 요청합니다. |

환경변수를 바꾼 뒤에는 다시 배포해야 적용됩니다.
