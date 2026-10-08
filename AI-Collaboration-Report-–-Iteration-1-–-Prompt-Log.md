# AI Collaboration Report – Iteration 1 – Prompt Log

Verbatim prompts for [[AI Collaboration Report – Iteration 1]].
- Text in square brackets marks pasted content left out.
- English glosses in parentheses were added by the authors.

## Shinseo Kim (Claude Code): P5–P8, Design Documentation v1.3

1. [09-29, with links to the proposal and the schedule sheet]
   ```text
   여기서 MVP 용 DB 만들기 해야하는데 지금 당장 해야하는건 
   1	P5	Feat: build local DB for school menu MVP	Programming - features	9/30/2026	2
   1	P6	Feat: store school menu in DB	Programming - features	9/30/2026	0.5
   1	P7	Feat: extract food feature by LLM	Programming - features	9/30/2026	2
   이거야 
   내 학교는 서울대학교이고 이미 서울대학교 메뉴 알려주는 어플리케이션이 있는 만큼 크롤링이나 데이터 가져오기가 가능한거 같아. 
   로컬 DB 로 학교 학식 메뉴 저장하고 
   LLM을 통해서 해당하는 음식에 대해서 자동으로 food feature extract 하는 프롬프트를 만들어야해 

   전체적인 프로포절 내용을 다 읽고 지금 당장 해야하는 3가지 작업에 대해서 어떻게 구현하면 좋을지 구체적인 계획을 세워줘
   ```
2. [09-29, feedback on the plan] "학식에 대해서는 오늘 날짜에 대해서 가져오는거로 해줄 수 있어? 나중에 수정하더라도 MVP에서는 당장 학교에서 오늘 뭐 먹을 수 있는지가 필요할거 같아"
3. [09-29] "권한 확인 내가 메뉴얼하게 해야하면 어떻게 해야 해결되지?"
4. [09-29] "api키는 어떻게 넣어야 안전해? 일단 내거 gemini 8000원 선결제 한거 사용해보려고 하느데"
5. [09-29] "manual 로 바꿨고 .env 추가했어 실행해줘"
6. [09-29] "현재 내 local db는 어떻게 만든거야 , 그리고 팀원들은 어떻게 사용할 수 있어?"
7. [09-29] "지금 내용과 각자 .env 에 api key 넣으면 그 날짜 db 각자 로컬에 받는 방법 정리해서 readme에 추가해줘"
8. [09-29, feedback on the README draft] "read me 전반적인 내용은 영어로 작성해주고 필수적인 내용만 한글로 작성해줘"
9. [09-29] "이제 전체 내용 git commit해줘 하나씩 / 대신 branch는 main 말고 MVP 로 새로 파서 해줘"
10. [09-29] "push 해줘"
11. [10-07] "현재 design documentation 도표중에 너무 복잡한 도표들이 많은데 간단히 만들거나 제거해줘 / design specification도 지금보다는 더 간결하게 수정해줘"
12. [10-08] "push 해줘"

**Revision:** prompt 1 → prompt 2.

## Mingyu Lee (OpenAI Codex): P10/P11

1. "Take a look at the current state and refer to the PR format."
2. "How would you change my part now? Refer to what I implemented earlier."
3. "Then finish my part and open an appropriate PR. Think of it as completing everything in my part so others can continue from there."

**Revision**
- Before: "How would you change my part now? Refer to what I implemented earlier"
- After: "How would you change my part now? Refer to what I implemented earlier: {specific implemation to refer}."

## Seungho Lee (Claude Code): P13/P14

1. "I have to do P13 and P14, based on the P9 version of the code. the code is in the MVP branch, and ive copied the branch into my feat-llm-question-engine. read the repo and the proposal.pdf, and implement codes for P13 and P14. write clean code, and do not modify the original code as much as you can. make commit frequently, and before making a commit, check my confirmation."
2. "혹시 브랜치 명을 feat/p14-llm-question-engine 으로 변경하고, 다시 코드 작성하고 싶은데, 가능함? 그리고 feat/p10-... 이랑 feat/p19-... 두 브랜치 참고해서, 적당히 호환되도록 하고 싶거든." (Rename the branch, rewrite the code, and make it compatible with the p10 and p19 branches.)
3. "env 넣었는데 다음과 같음. 수정하고, 알아서 테스트해봐 [error log pasted]" (I put in the key and got this; fix it and test it yourself.)
4. "3.5 flash는 1분에 5번밖에 요청 못한다는데, 다른 더 좋은 방법 없어? 더 자주 요청할 수 있는 무료 모델. 제미나이아니어도됨" (3.5 Flash allows only 5 requests a minute; is there a free model with a higher limit? It doesn't have to be Gemini.)

**Revision to Claude:** prompt 1 → prompt 2.

**Revision to the engine's system prompt to Gemini** (`prompt.py:22`)
- Before: "Never repeat a question, or ask one with the same meaning as an earlier one … 'Doesn't matter' and 'Not sure' tell you nothing about that question."
- After: "Never ask again about a topic already asked (e.g. rice after a rice question), in any wording, whatever the answer was. 'Doesn't matter' and 'Not sure' mean the user has no preference there: move on to a different topic."

## Bonjae Ku (Claude Code): P17/P19

1. [10-07] "MVP에 새로운 브랜치(LLM question engine)이 merge 되었음. 현재 UI wiring branch와의 conflict를 해결하고, UI wiring이 LLM question engine의 interface를 정확히 wiring해. DecisionEngine과 LLM engine 중 선택해서 비교할 수 있게 구현."
2. [10-07] "실제 폰 연결 안되는 중인데, 해당 부분 찾아서 해결"
3. [10-07] "일단 현재 변경점 커밋. 커밋할때는 기존 PR 참고해서 메시지 작성. Test 다 잘 작성한지 확인."
4. [10-08] "현재 브랜치에 대한 리뷰 사항이야. 해당하는 부분 수정해서 커밋"

**Revision**
- Before: "커밋할때는 기존 PR 참고해서 메시지 작성하고"
- After: "docs 커밋 합치고, 지금 커밋 설명이 너무 줄줄이니까 keep it concise"
