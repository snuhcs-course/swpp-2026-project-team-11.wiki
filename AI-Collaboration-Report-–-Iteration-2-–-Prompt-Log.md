# AI Collaboration Report – Iteration 2 – Prompt Log

Input prompts sent during Iteration 2 (2026-10-09 ~ 2026-10-23), quoted verbatim and not cleaned up. Agent replies are not included. Back to [[AI Collaboration Report – Iteration 2]].

Each member exports their sessions with the course [session exporter](https://github.com/snuhcs-course/session-exporter), removes keys and personal data, and pastes the prompts under their name as `[MM-DD, PR or branch] "prompt"`.

## Bonjae Ku (Claude Code)

From the three exported Claude Code sessions (10-09 to 10-23). Links and screenshots are noted in square brackets.

1. [10-09, A2 Cloudflare tunnel, with a screenshot] "emulator에서 돌리니까 이런 에러 발생."
2. [10-09, A2 Cloudflare tunnel, with a screenshot] "이번엔 이렇게."
3. [10-09, A2 Cloudflare tunnel] "일단 지금 브랜치에 있는 것 커밋. 이전 커밋 양식 맞춰서"
4. [10-09, iteration-1-demo, PR #4] "현재 iteration-1-demo 브랜치가 잘 작동하는지 확인해야 해. 영상대로 작동하는지"
5. [10-09, iteration-1-demo, PR #4, with a screenshot] "Screen_recording_20261009_105259.mp4로 대체 후 커밋. README도 수정해야 하는데, demo를 돌릴 수 있는 설명이 필요해."
6. [10-09, iteration-1-demo, PR #4] "35초짜리 영상 커밋은 제거. 필요없음"
7. [10-09, iteration-1-demo, PR #4] "오케이 푸쉬해"
8. [10-09, iteration-1-demo, PR #4] "PR 생성해. 간단하게 documentation 수정한거니까 그 부분에 대해서만"
9. [10-09, AI-generated markers]
   ```text
   현재 브랜치에 AI generated code는 주석으로 표기 해줘야 함.
   Q1. AI-generated code는 반드시 코드 내에 주석으로 표시해야 하나요?
   네. AI-generated code를 코드 내 주석으로 표시하는 것은 필수 항목입니다. 다만 Iteration 1에서는 가이드라인 공지가 늦었던 점을 고려하여, 가능한 범위에서 표시해 주세요. 기존에 Co-Authored-By 등의 커밋 트레일러로 AI 사용 내역을 기록한 경우 해당 내용을 보고서에 명시해주시면 해당 기록도 평가 시 함께 고려하겠습니다. 다음 Iteration부터는 공지된 제출 양식에 맞추어 코드 내에 표시해 주세요.

   그래서 모든 파일에 주석을 추가해야할 것 같음.
   ```
10. [10-09, AI-generated markers] "이거 참고해서 그냥 일단 전부 주석 추가해"
11. [10-09, AI-generated markers] "커밋한번에 하고 브랜치에 그냥 푸쉬해"
12. [10-13, PR #5 review]
    ```text
    PR review 작성. remote에 있는 feat(P7/P8): menu preprocessing, Supabase database and daily automation- #5
    리뷰 작성. 바로 사이트에 올리지 말고, 여기에 먼저 초안 컨펌 받아.
    verbose하지 않고 짧게 수정 필요한 부분만 언급해서 리뷰 작성.
    ```
13. [10-13, PR #5 review] "저 3개면 충분한지, 또 3개가 적합한지 재확인."
14. [10-14, PR #5 review] "현재 브랜치에서 구현된 부분에 대해 설명이 필요."
15. [10-14, PR #5 review] "pr5 브랜치의 변경사항을 의미한 것임"
16. [10-14, PR #5 review] "구글 스프레드 시트 접근 가능해?"
17. [10-14, PR #5 review, a link to the schedule sheet only]
18. [10-14, P12 feature benchmark]
    ```text
    스프레스시트에 있는 스케줄 참고. 나는 test 작성해야하는 역할이야(일반적인 구현 테스트보다는 구현 모델 평가 구현). 앞선 구현에 dependent하지 않게 test는 구현할 수 있으니까, 별도 브랜치에 작성하고 앞선 구현 merge되면 rebase하면 됨.
    테스팅해야될 순서: feature extraction -> main test(MVP1 vs 2)
    feature extraction assessment 구현: 현재 feature는 메뉴별로 23dim vector(0~1 score)로 정의되고, preprocessing된 menu name을 LLM에 넣어주면 output으로 feature vector 출력.
    이게 "잘" 작동하는지 확인하기 위해 여러 종류의 테스트가 필요함.
    1. 일관성: 여러 번 돌려 feature 별 표준편차 확인
    2. 분포: feature별 히스토그램 분포 확인 (너무 쏠려있는지 않는지)
    3. Triplet test: “A는 C보다 B에 더 가까워야 한다”(예: 짬뽕은 케이크보다 라면에 가까워야 함)를 50–100개 만들어 통과율 확인
    4. 논리 검증: hot cold 동시 안됨 등..
    5. 사람 라벨과 비교: 이건 직접 해야할 것 같은데, 관련 데이터셋 있으면 적극 활용.
    추가적으로 feature extraction의 성능을 평가할 수 있는 방법이 있으면 제시. 우선 코딩에 바로 뛰어들지 말고, 평가 방법/척도 먼저 확정하고, 각 방법들에 대한 평가 구현 방법을 우선 제시.
    ```
19. [10-14, P12 feature benchmark]
    ```text
    1. 7, 8번은 필요한지 잘 모르겠음. 1-6으로 구현. downstream 영향은 우선 feature extraction의 성능이 통과 가능하다고 나오면 MVP 1 vs 2 test에 구현할거야.
    2. 라벨링은 input으로 주어진다고 가정하고 코드로 구현
    3. 그렇게 해
    4. API 예산 소모를 최소화하기 위해 여러 번 돌려놓고 결과 저장 후 여러 테스트에 사용.
    5. 추가해
    ```
20. [10-14, P12 feature benchmark] "PR #5가 merge 될거야. 여기에 rebase할거를 가정하고 작성해봐. Menu Preprocessing이 될거여서 merge되었을 때 잘 작동하도록 작성"
21. [10-14, P12 feature benchmark] "학식 메뉴: invariant 메뉴, 매일 달라지는 메뉴(variant)로 구분 가능. LLM을 사용하는 이유는 매일 달라지는 메뉴를 핸들링하기 위함. invariant는 사실 미리 뽑아놓고 db화 해놓으면 사용 가능. 이 부분에 대해, 과거 여러 날짜에 대해 variant 메뉴들을 모아서 이것들을 잘 핸들링하는지 확인하는 것이 중요하므로 이것에 맞게 invar/var 나눠서 테스트 구현."
22. [10-14, P12 feature benchmark] "일단 커밋 이전꺼 참고해서 잘 나눠서 하고, 다른 브랜치에 이제 메인 테스트 코드 작성할거임."
23. [10-14, P16/P17 engine benchmark]
    ```text
    평가 기준: 확정까지 필요한 질문 개수, first-pick acceptance rate, latency/API cost per session을 기록 + 각 상황 별 성공/실패 여부를 따르는지

    테스트 방식: 시행 횟수 상황별 100번씩. decision tree는 결정론적이므로 1번, LLM은 5번 반복 실행(5 * 100 = 500 calls). LLM test: LLM이 원하는 메뉴를 스스로 임의로 정하고 테스트 자동화 / human test: 실제로 직접 돌려보면서 테스트.
    상황:
    유저의 메뉴 확정 여부(먹고 싶은 메뉴가 학식에 있는 경우, 먹고 싶은 메뉴가 학식에 없는 경우, 먹고 싶은 메뉴가 여러 개인 경우)에 따라 구별
    성공/실패 정의:
    메뉴가 학식에 존재 - 추천해준 메뉴가 원하던 메뉴가 맞는지(binary) + 다르다면 feature similarity 계산
    메뉴가 학식에 존재 x - feature sim 계산
    원하는 메뉴가 여러 개 - 여러 개 중 1개라도 만족하면 성공

    일단 이렇게 test 구현 생각 중이고, 너가 생각했을 때 추가하면 좋을 것 같은 성능 비교 test를 구현해봐도 좋아. 지금 이 과정은 MVP 1과 2의 성능을 평가해서 더 좋은 것을 선택하려는 과정임. 일단 구현바로 하지 말고 구현 plan 작성 후 나한테 설명
    ```
24. [10-14, P16/P17 engine benchmark]
    ```text
    1. 사실 규모는 나중에 변경할 수 있으니 일단 유지
    2. 일단 유사도는 모든 경우에 다 기록을 해놓고, threshold는 전체적인 경향성을 보고 정해야 할 듯 함.
    3. 원하는 메뉴가 볶음밥이고, 추천한 메뉴가 소고기 볶음밥이면 당연히 오케이해야겠지만 원하는 메뉴가 닭고기 볶음밥인데 소고기 볶음밥을 추천해주면 안됨. 그러니까 추천하는 메뉴가 원하는 메뉴의 subset인건 상관없음.
    4. 다 필요해 보임. 일단 구현해봐. 특히 유저의 확신도(애매한 정도)를 보는 것은 반드시 필요해 보임.
    ```
25. [10-14, P12, A2 Cloudflare tunnel] "이 내용들도 우선 커밋으로 잘 정리하고, cloudflare를 마무리해야됨."
26. [10-16, A1 pytest, PR #7] "지금 iter2 브랜치들(로컬이나 리모트 pr 올라간 것들이나) 다 MVP에서 시작하는데, iter2용 브랜치를 하나 만들 예정임. 여기에 기존에 필요했던 것들인 pytest로 기존 test 추가, cloudflare 도입, CLAUDE.md 추가하기를 넣어놓고, 기존 iter2 based branch를 여기에 rebase하는 것이 깔끔할 것 같음. 우선 i2 브랜치 파는것부터 진행해. i2-main을 MVP 복사해서 파고, 위에 것들은 feat/i2-a1, a2 ... 로 추가.(기존 계획이 아니기 때문에)"
27. [10-16, A1 pytest, PR #7] "어떤게 conventional해? iteration이 끝날때마다 main에 merge하는게 맞나? 기존 MVP를 어떻게 할지 고민"
28. [10-16, A1 pytest, PR #7] "생각해보니, 그냥 현재 MVP 브랜치에 작업하는게 맞는 것 같음. 대신 iteration 태그를 잘 붙이기. 우선 a1-pytest부터. 전에 했던 feature extractor test같은, design을 위한 test말고 정말 code가 제대로 작동하는지 작성했던 test들은 모두 pytest로 사용할 수 있게 이전. 당연히 requirements에도 pytest 추가"
29. [10-16, A1 pytest, PR #7] "pytest가 django backend test까지 한번에 진행하고 있어?"
30. [10-16, A1 pytest, PR #7] "내 터미널에서 metchu 환경에서 돌리면 ㅔytest backend하면 에러많이 나는데. 어디서 돌린거야?"
31. [10-16, A1 pytest, PR #7] "이거 일단 PR 올리자. PR 문구는 이전거 참고. branch 이름도 feat/i2-a1-pytest로 변경해서 올리고"
32. [10-16, A3 AGENTS.md, PR #8] "다음은 AGENTS.md 작성. 이걸 잘 작성하는건 정말 중요함. 어떤 식으로 작성하는게 좋을까?"
33. [10-16, A3 AGENTS.md, PR #8] "지금의 관례들(Commit 메시지, PR 내용 등)을 명시. 단 commit push를 직접하는 경우도 있으니까 에이전트가 강제로 하게하진 말고 양식만 넣어놓기. 돌리기전에 pytest 돌리고 push, 구현한 내용에 대해서는 반드시 pytest 추가 등등을 명시. 위에 너가 꼽은 꼭 들어가야할 내용을 포함해서 AGENTS.md 작성"
34. [10-16, A3 AGENTS.md, PR #8] "gitgub secrets and variables에 API key 저장되어 있어서 이거 사용하라는 부분 추가"
35. [10-16, A3 AGENTS.md, PR #8] "Actions secrets and variables 부분 직접 확인한거야? 접근 가능해?"
36. [10-16, A3 AGENTS.md, PR #8] "연결했고, 다시 확인"
37. [10-16, A3 AGENTS.md, PR #8] "지금 AGENTS.md에는 당연한 내용들이 좀 들어가있는 듯함. 당연한 내용은 빼고 필요한 부분만 남기고, keep code clean and concise이라는 내용도 추가"
38. [10-16, A3 AGENTS.md, PR #8] "아니 PR 여는 페이지까지만 해 확인 후 내가 올림"
39. [10-16, A2 Cloudflare tunnel, PR #9] "이제 마지막으로 cloudflare 브랜치. 이거는 수정사항도 많고 아직 작동하는지 확인을 안해봤어. 다시 한번 확인"
40. [10-16, A2 Cloudflare tunnel, PR #9] "돌리고 싶은 때 방법을 잘 기록해놔야 돼. 방법을 알려줘"
41. [10-16, A2 Cloudflare tunnel, PR #9] "지금 무료 터널 사용량 제한 같은게 있어? 그냥 계속 켜놓으면 괜찮은건가?"
42. [10-16, A2 Cloudflare tunnel, PR #9] "작동하는 것 확인했음. 마지막으로 dead code 있는지 확인하고, PR 올려(올리는 화면까지만)"
43. [10-16, PR #6 review] "PR6이 올라왔음. 리뷰 수행, 중요한 요소 순서로."
44. [10-16, PR #6 review] "지금 PR의 benchmark가 의미하는게 뭐야? 새로운 구현이 성능이 오히려 떨어져보이는데"
45. [10-16, CI workflows] "Workflow에 Test자동으로 돌아갈 수 있게 등록되어 있는게 있는데 어떤거야?"
46. [10-16, CI workflows] "test 업데이트되면 workflow로 돌아가는 test들도 자동으로 업데이트되는거야?"
47. [10-16, CI workflows] "두 워크플로를 backend로 합치고 세부 구분을 안에서 하는게 낫겠음"
48. [10-19, PRs #10, #11 review] "PR10, 11에 대해 리뷰 작성, 중요하거나 치명적인 순서로. 텍스트로 주면 내가 직접 올릴거야"
49. [10-19, PRs #10, #11 review] "gh로 그냥 게시해"
50. [10-19, PRs #10, #11 review] "리뷰에 대한 수정 확인. 추가로 리뷰할 사항 없나?"
51. [10-19, PRs #10, #11 review] "v1, v2가 정확히 뭐야? 날짜별 db야?"
52. [10-19, PRs #10, #11 review] "왜 v1, v2로 남겨둬야 하는거야? 이해가 안됨"
53. [10-19, PRs #10, #11 review] "뭐가 문제인지 모르겠음. v2로 쓰면 문제 해결인거야?"
54. [10-19, PRs #10, #11 review] "그건 그냥 그렇게 설정해서 쓰면 되는거 아니야? 코드 수정이 필요해?"
55. [10-19, Android build] "현재 MVP android studio에서 build하는데 엄청 오래 걸려. 아직도 안됨. 이유 있음?"
56. [10-19, Android build]
    ```text
    in <module>
        import dj_database_url
    ModuleNotFoundError: No module named 'dj_database_url'
    ```
57. [10-19, schedule sheet]
    ```text
    이전 대화에서 PR내용 구현할 때 사용한 토큰 사용량 + 마지막 커밋아이디 확인
    test: run the backend tests with pytest
    feat: serve the API through a Cloudflare Tunnel
    docs: add AGENTS.md for coding agents

    + feat(i2-P3/P4): OpenRouter for the LLM engine and fewer repeated questions 리뷰할 때 사용한 토큰
    ```
58. [10-19, A4 menu model, daily menu run] "MVP 업데이트 됐음. 서버 돌릴 때 새로운 feature extractor 사용해보려고 하는데 어떻게 해야하지? 원하는날짜 메뉴db 가져오는 기능도 구현되어 있는건가?"
59. [10-19, A4 menu model, daily menu run] "일단 멈췄고, 지금 제미나이 모델을 뭘 쓰고 있는지 확인."
60. [10-19, A4 menu model, daily menu run] "openai api key를 env에 추가했는데, 이 모델을 사용할 수 있도록 configuration"
61. [10-19, A4 menu model, daily menu run] "오늘 메뉴 extraction 실패한거 gpt luna로 수행"
62. [10-19, A4 menu model, daily menu run] "충전했음. 재시도"
63. [10-19, A4 menu model, daily menu run] "사이트에는 반영됐는데, 돌아가기 시작하면 알려줘"
64. [10-19, A4 menu model, daily menu run] "새로운 openai key를 발급받았음. 다시 시도"
65. [10-19, A4 menu model, daily menu run] "Extraction 다했으니까, 서버 열기. 서버 여는 코드는 이전과 똑같나? 내가 직접 열게"
66. [10-19, A4 menu model, daily menu run] "지금 서버 접속이 안되는데?"
67. [10-19, A4 menu model, daily menu run] "지금 현재 터미널 서버 로그 확인. 앱에서는 LLM도 정상 동작했는데 왜 자꾸 무슨 에러가 뜨는거야?"
68. [10-19, A4 menu model, daily menu run] ".env에 api key를 넣었는데도 여전히 에러코드 발생중인데. 다시 확인"
69. [10-19, A4 menu model, daily menu run] "갑자기 서버 연결이 안됨. 바꾼건 api key 넣은 것밖에 없음"
70. [10-19, A4 menu model, daily menu run] "rebuild해도 안됨"
71. [10-19, P12 feature benchmark]
    ```text
    일단 이 브랜치는 두고, 기존에 만들었던 test 브랜치 다시 확인필요. 바뀐 부분이 조금 있어.

    우선 testing과 benchmarking이라는 단어를 구분해서 사용: testing은 단순 code maintaining/quality, 코드가 의도한대로 잘 작동하는지를 확인하는거고
    Benchmark은 design choice를 결정하기 위한 experiement들이야.
    내가 맡은 benchmarking 부분또한 이런 것들을 확인하기 위한 과정이고.

    Feature extraction benchmark 브랜치부터 수정.
    2. feature extraction testing부터 손볼거임. 회의 결과 이걸 정확하게 평가하기 어렵다는 결론을 얻었어. 그래서 여기서는 최소한의 테스트만을 수행.

    Human Reference Data (Planned)
    - 3–4 raters score dishes across categories using the same rubric
    - Review actual recipe/serving examples before judging recipe std
    - Build 50–100 food-similarity triplets including close alternatives

    Extractor Stability & Validity Checks
    - Compare LLM feature means with human labels & rater agreement
    - Repeat extraction and shuffle food/feature order to test stability
    - Check 33 keys, std² ≤ mean × (1 − mean), histograms & collisions

    Downstream Recommendation Impact
    - Hold question engine policy fixed and compare AI-extracted vs human-reviewed features
    - Measure first-pick acceptance & interactions to acceptance; calibrate answer model with real user logs

    지금까지 결정된 사항임. 결정된 부분을 구현할건데, 기존에 있던 커밋들을 수정하든지 해서 커밋 내역은 깔끔하게 유지. 위에 결정된 사항을 구현에 옮길 것. 바로 옮기진 말고, 현재 구현할 수 있는 형태까지 일단 plan 나한테 먼저 보고할 것. 최대한 깔끔하게 구현하고 수정하는 과정에서 dead code 없도록 구현. human reference data같은건 양식이 있다고 상정하고 구현: human이 그 양식에 맞추어서 평가하면 됨. 위에서 triplet이 human reference에 들어가있는데, 이건 기존처럼 AI generated version 사용해도 되니까 일단 input interface 완벽하게 구현
    ```
72. [10-19, P12 feature benchmark]
    ```text
    1. 맞음
    2. 일단 label은 남기기. 따로 평가하는 구현도 남겨놔
    3. 괜찮음.

    이대로 구현 시작
    ```
73. [10-19, P12 feature benchmark]
    ```text
    오늘 태깅한 10/20 메뉴로 돌려 봤습니다.
    이 내용이 어디 저장되어 있어?
    ```
74. [10-19, P12 feature benchmark] "실제 현재 구현에 대해 테스트를 돌리고 그 결과를 저장해. 그렇게 할 수 있도록 파이프라이닝 되어 있지? 안되어 있으면 구현해놓고, 실험을 해볼 수 있는 명령어도 제시해"
75. [10-19, DT answer updates, with a screenshot] "지금 저 밑에 선택에 따른 점수가 정말 맞는 표현이야? +1, +0.5 이런거"
76. [10-19, DT answer updates]
    ```text
    차이는 베이지안 업데이트 쪽에만 있습니다
    이게 무슨 의미지?
    ```
77. [10-19, DT answer updates] "각 선택별 업데이트를 명확하게 정리해서 보고해"
78. [10-19, DT answer updates] "일단 페이지로 만들어봐"
79. [10-20, P12 feature benchmark] "우선 그러면 평가자 데이터를 만들 수 있게 사람이 보고 레이블링할 수 있는 엑셀 파일을 만들어줘."
80. [10-21, P12 feature benchmark] "지금 엑셀 파일에서 메뉴는 그냥 정한거야? 랜덤해보임. 그리고 너무 쉬워보임."
81. [10-21, P12 feature benchmark] "일단 invariant 메뉴 모두 포함 + variant와 비슷한 메뉴 예시 추가"
82. [10-21, P12 feature benchmark]
    ```text
    엑셀에 고정메뉴 + 매일 바뀌는 메뉴가 구분되어 작성이 안되어 있는데.
    그리고 variant/invariant 어떻게 정의하는지 확인
    ```
83. [10-21, P12 feature benchmark] "현재 구현된 테스트 종류 정리."
84. [10-21, P12 feature benchmark] "현재 feature extraction 결과표도 엑셀로 export, human reference와 같은 양식으로"
85. [10-21, P12 feature benchmark] "benchmark 결과가 너무 정리가 안된 상태로 디렉토리 1개에 들어있어. 위에 #대로 정리해서 구성해놓고, 다른 설정으로 돌릴 때도 정리되게 코드 수정해"
86. [10-21, P12 feature benchmark] "우선 지금까지 결과 잘 나눠서, feature extractor benchmark 브랜치에 커밋해."
87. [10-21, A4 menu model, PR #12] "지금 브랜치: llm-config의 변경사항은 폐기해도 돼?"
88. [10-21, A4 menu model, PR #12] "i2p12 branch에 이미 똑같은 변경사항 반영된거 아니야?"
89. [10-21, A4 menu model, PR #12]
    ```text
    지금 정리가 꼬였어.
    a4 llm config는 실험 제외하고 llm config 구현 한 부분까지만 커밋 올리고 pr올려서 MVP에 merge하고, i2p12를 새로운 MVP로 rebase해서 실험 결과까지 여기에 얹어야 해. 이해했어? 민감한 작업이라 이해한 부분 설명하고 너가 할 작업들 설명
    ```
90. [10-21, A4 menu model, PR #12] "진행해. push는 직접할게"
91. [10-21, A4 menu model, PR #12]
    ```text
    ~/projects/swpp-2026-project-team-11 feat/i2-a4-menu-llm-config !7 ?3
    ❯ git switch feat/i2-p12-feature-benchmark
    fatal: 'feat/i2-p12-feature-benchmark' is already checked out at '/private/tmp/claude-501/~-projects-swpp-2026-project-team-11/e0e6a88f-2161-4be7-8cdb-5f148809d073/scratchpad/p12b'

    내가 터미널에서 checkout이 안돼
    ```
92. [10-21, A4 menu model, PR #12]
    ```text
    A4 PR review:
    okay. One follow-up: the daily GitHub Actions run (daily-menu.yml) only passes and checks GOOGLE_API_KEY, so switching providers there also needs METCHU_MENU_MODEL (repo variable) and OPENAI_API_KEY (secret) in the workflow env and its key check.|
    반영해서 수정해
    ```
93. [10-21, A4 menu model, PR #12] "머지됐음. 이제 i2-p12 rebase하고 benchmark 내용 + luna 실험 결과 커밋."
94. [10-21, A4 menu model, PR #12] "PR body 작성"
95. [10-21, P16/P17 engine benchmark, with a screenshot]
    ```text
    일단 feature benchmark 남겨두고, question engine benchmark 브랜치로 변경해서 이에 해당하는 수정사항 적용.
    피피티 슬라이드 참고해서 구현할 부분 설명. 메인 평가 기준은 4개: Comparison: number of questions, first-pick acceptance rate, and latency/cost per session.
    야.
    ```
96. [10-21, P16/P17 engine benchmark]
    ```text
    1. i2 p16, p17이야. 이름은 좋음.
    2. 베이스라인 일단 설정 다양하게 해서 테스팅해보는 것도 좋을 듯.
    3. 기본안대로
    ```
97. [10-21, P16/P17 engine benchmark] "dead code나 필요없는 부분 정리. 전후로 작동 잘 하는지 확인"
98. [10-21, P16/P17 engine benchmark] "실제 실행하기에 앞서 각 부분에서 어떤 모델 사용하는지, 어떤 API key에서 소모하는지 확인해야함"
99. [10-21, P16/P17 engine benchmark] "일단 GPT key로 변경해서 luna 사용해서 테스트해. 여기에 이미 결제한 사용량이 남아있음. 작은실험부터."
100. [10-21, P16/P17 engine benchmark] "지금 test run에서 나온 결과를 바탕으로 real test run 돌릴 때 수정해야 할 부분 다시 제시."
101. [10-21, P16/P17 engine benchmark] "시뮬레이션 사용자에게 주는 프롬프트가 어떻게 돼?"
102. [10-21, P16/P17 engine benchmark]
     ```text
     기준에 대해서 1. LLM한테 다시 묻는 방식 2. rule based를 더 느슨하게, 명확하게 정의해서 치즈버거 추천해도 햄버거를 원하면 통과
     어떤 방법이 좋아보임?
     ```
103. [10-21, P16/P17 engine benchmark] "질문 수 상한은 우선 20개로"
104. [10-21, P16/P17 engine benchmark]
     ```text
     일단 1번 반영, 3번은 분모 통일 필요.
     2번: luna가 너무 너그러운 것 같은데. 조금 더 엄격하게 보도록 prompting.

     전체 실행 이전에 테스트런 다시 돌려서 개선되었는지 확인.
     ```
105. [10-21, P16/P17 engine benchmark] "실행하봐. 백그라운드로 하는 것 잊지말고"
106. [10-22, P16/P17 engine benchmark] "LLM의 첫 추천 0프로가 믿기지 않음. 결과를 봐야 알 것 같은데, 로깅된 결과 있지?"
107. [10-22, P16/P17 engine benchmark] "일단 LLM simulation을 위한 prompt 꼼꼼하게 확인. 현재 testcase coverage에서 다 잘 작동하는지 확인해야해. 또 full run을 돌렸는데 잘못 결과나오는 이런 케이스가 있어서는 안됨."
108. [10-22, P16/P17 engine benchmark] "프롬프트 검사 파일을 이해 못했어. 프롬프트를 쓰기 전에 검사를 한다는거야?"
109. [10-22, P16/P17 engine benchmark] "이런건 커밋하지 마. 그냥 프롬프트 테스팅 용이니까. 그러면 지금 다시 전체 실행을 돌리면 되는건가? DT 버전은 결과 다 나와있는 상태야?"
110. [10-22, P16/P17 engine benchmark] "두 full run이 비교 가능하게 구성되어야 해. input 및 LLM simulator, output하는 결과 interface가 동일하게 구성되어 있어?"
111. [10-22, P16/P17 engine benchmark]
     ```text
     Only the simulated user's prompts differ (intentionally);
     이건 왜?
     ```
112. [10-22, P16/P17 engine benchmark] "두 run은 DT와 LLM 두 engine을 얘기한 것이었어."
113. [10-22, P16/P17 engine benchmark]
     ```text
     최대한 통일해, 그래야지 공정한 비교가 가능함.
     LLM의 경우 지금 full run에서 call이 어디서 많이 일어나고 있는거지? Stochasity가 크지 않다면 반복 횟수는 줄여도 될 것 같은데, 이전 run에서 이부분 확인.
     ```
114. [10-22, P16/P17 engine benchmark] "prompt, selection결과, question 결과 등 모두 저장하는지 확인. run 이후 분석에서 무엇에서 틀렸는지 확인할 수 있게. comparison metric(first pick acceptance, latency)등은 당연하고. 우선 어떤 값들을 저장하고 비교하고 있는지 나한테 먼저 보고해. 실행은 아직"
115. [10-22, P16/P17 engine benchmark] "일단 모두 저장해. 수MB정도는 감당할 수 있음."
116. [10-22, P16/P17 engine benchmark] "1번으로 수행. small run에서 문제 없으면 바로 full run으로 넘어가. background에서 돌리고, network connection 끊겨서 안돌아가는건 marking해두고 잠시 작업 중지해"
117. [10-22, P16/P17 engine benchmark] "돌아가는 동안, 현재 run을 영향 주지 않는 선에서 코드 리팩토링 및 커밋 정리. docs도 그거에 맞게 잘 정리하고, result 부분은 나오면 채울 수 있는 상태로."
118. [10-23, P16/P17 engine benchmark] "인터넷 연결이 바뀌었어. 다시 확인"
119. [10-23, P16/P17 engine benchmark]
     ```text
     지금 run만 남겨.
     ❯ git checkout feat/i2-p16-p17-engine-benchmark
     fatal: 'feat/i2-p16-p17-engine-benchmark' is already checked out at '/private/tmp/claude-501/~-projects-swpp-2026-project-team-11/e0e6a88f-2161-4be7-8cdb-5f148809d073/scratchpad/eng'
     ```
120. [10-23, P16/P17 engine benchmark] "first pick acceptance가 왜 저렇게 낮은지 모르겠음. 다시 결과 확인해봐. 틀린 경우 왜 틀렸는지 분석"
121. [10-23, P16/P17 engine benchmark] "보고할 때 aggregate해서 보는건 필요 없고 다 situation 별로 나눠서 보는게 맞음. 지금 csv는 있으니까 이걸 시각화해서 보기 편하게 plot해"
122. [10-23, P16/P17 engine benchmark] "일단은 현재 분석 + plot까지 포함해서 md report 1장 작성. 어렵게 줄줄 풀어서 가독성 떨어지게 하지 말고, 간단하게 benchmark 어떻게 꾸렸는지 + 어떤 기준으로 평가했는지 + 결과는 어떻게 나왔는지(plot) 구성. Plot은 구성에 맞게 다시 그려도 됨."
123. [10-23, P16/P17 engine benchmark] "report 및 plot 포함해서 커밋하기."
124. [10-23, P16/P17 engine benchmark] "Push하고 PR열기전에 마지막 점검. 불필요한 코드 없는지, 리팩토링 필요한 부분 없는지."
125. [10-23, P16/P17 engine benchmark]
     ```text
     1. 합쳐
     2. aggregate는 아무 의미 없는 지표. 빼
     ```
126. [10-23, PRs #13, #14]
     ```text
     ❯ git push origin feat/i2-p12-p17-engine-benchmark
     error: src refspec feat/i2-p12-p17-engine-benchmark does not match any
     error: failed to push some refs to 'https://github.com/snuhcs-course/swpp-2026-project-team-11.git'
     ```
127. [10-23, PRs #13, #14] "지금 push한 브랜치에 대해서 PR 작성"
128. [10-23, PRs #13, #14 review fixes]
     ```text
     올린 PR에 대해 리뷰 + test ci가 들어왔음. 해당하는 부분 수정 필요.
     우선 feature extraction부터 해당하는 부분 수정: RISK HIGH는 무조건 수정하고, medium은 너가 판단해서 수정해야할 부분 수정.
     ```
129. [10-23, PRs #13, #14 review fixes]
     ```text
     git push origin feat/i2-p12-feature-benchmark
     이건 현재 브랜치와 관련없이 해도 되는건가?
     ```
130. [10-23, PRs #13, #14 review fixes] "마찬가지로 p16, p17도 리뷰 사항, ci 오류 등 반영해서 수정"
131. [10-23, PRs #13, #14 review fixes] "너가 봤을 때 feature bench브랜치에서 copilot이 새로 지적한 문제가 합당해? 굳이 고칠 필요 없어 보임"
132. [10-23, PRs #13, #14 review fixes] "Question engine에서 copilot review 확인. high는 고치고, medium 중 너무 corner case다루는 것 같은건 고치지 마."

## Shinseo Kim (Claude Code): P7–P9, PR reviews

From the two exported sessions. Links and pasted content are left out in square brackets; answers picked from the agent's multiple-choice questions are not listed.

1. [10-12, feature values sheet] "하루에 메뉴 대략 몇개야?"
2. [10-12, feature values sheet] "feature 지금 어떻게 골라지고 뭐가 있어?"
3. [10-12, feature values sheet] "현재 feature value를 메뉴수 * 각 feature  의 0~1 값을 시트로 출력해줘"
4. [10-13, P7/P8 planning, with a link to the schedule sheet]
   ```text
   여기서 iteration2 에 내가 맡은 작업을 해야해

   feat: daily school menu data preprocessing
   feat: DB migration from local to server

   이거 해야하는데
   feat: daily school menu data preprocessing에 대해서는

   음식 data preprocessing
   한 메뉴에 여러 구성인 경우(단 메인 메뉴가 여러개인 경우) -> 메인 하나로 바꾼다 or feature 평균
   학식에 제육 & 칼국수가 나오면?
   돈까스 + 카레우동 ?
   메뉴명이 돈까스&카레우동 > 별개의 음식으로 나눠서 돈까스 feature , 카레우동것도 뽑고 둘 중 하나가 걸리면 묶어서 추천만 하면 될 듯
   이름이 비슷한 경우 하나로 해야할지 ~버거 ㅇ거 하나로 하는게 맞나
   매일 같은 햄버거 같은 경우 rule base로 하나로 합치자
   마라탕 / 즉석마라탕 = 하나로 합침. ai가 알아서 같다는 것 판단햇다고 쳐. 마라탕을 추천해야할 때 먹을 수 잇는 장소로 둘 다 나와야 하는 건가?
   핫치킨버거 / 통새우버거 = 이거는 따로 한다
   ai로 그냥 모든 메뉴의 비슷한 거 합치기를 맡기고 인간이 평가

   이렇게 브레인 스토밍 했어

   feat: DB migration from local to server
   ㅇ거는 지금은 로컬 서버에 돌리는데
   어차피 우리 전체 계획이 자주 db에서 가져오기 보다는 한번 그날 음식 db를 가져와서 딜레이가 조금 있어도 구현이 쉬운 supabase쓰려고 해

   각 구현에 대해서 구체적으로 planning 해주고 내가 직접 해야하는 부분이 있다면 알려줘 (supabase 계정 만들기, .env 수정하기 등 )

   또한 지금은 planning 만 하지만 코딩을 할떄에는 git commit 을 작은 feat 별로 나눠서 하고
   최종 다 만들었을때에는 PR 도 남겨야해
   ```
5. [10-13, feedback on the plan]
   ```text
   음식 메뉴 preprocessing 할때 추가로 몇일치 학교 음식 확인해서 항상 고정 메뉴로 나오는 것들이 있을테니까 그 부분에 대해서는 항상 같은 룰을 적용하도록 고정 메뉴 먼저 확인하고 룰 추가해줘

   앞으로 해야할 일이 매일 자동실행과 DB 말고 서버도 로컬이 아니라 다른 서비스로 구현하는 건가?
   ```
6. [10-13, P8, with a screenshot of Supabase] "여기서 뭐해야해?"
7. [10-13, P8, with a screenshot] "이렇게 뜨는데"
8. [10-13, P8] ".env 열어줘"
9. [10-13, P8] "supabase 됐어"
10. [10-13, P7 review CSVs]
    ```text
    review_2026-10-13.csv

    여기는 전반적으로 맞긴 한데 우거지순대국&떡갈비조림 이런 경우처럼 여러개일떄 하나로 합치는 경우 떡갈비나 순대국밥으로 합칠때 잘 핸들링 되었는지 확인해주고

    fixed_review.csv 여기는 수정사항 써놨어 확인해줘
    ```
11. [10-13, daily workflow, PR #5]
    ```text
    1. gitub에서 매일 자동으로 돌아서 그날 메뉴 한번 가져오게 만들어주고
    2. 위의 내용 완료한 이후에 PR 하는것도 진행해줘
    ```
12. [10-13, PR #5] "pr 리뷰 됐는지 확인해줘"
13. [10-13, PR #5] "리뷰어 지정해줘"
14. [10-17, PR #5 review]
    ```text
    친구들이 pr 리뷰 해줬는데
    구시아 메뉴 업데이트는 지금 당장 말고 다음에 할거고 나머지 고쳐야 할점 있는지 확인해줘
    ```
15. [10-17, PR #5, Design Documentation v1.4] "push 해주고 wiki documentation에 내가 한 부분 수정된 부분이 있으면 간결하게 수정된 버전으로 바꿔줘"
16. [10-17, with a link to the schedule sheet]
    ```text
    schedule 에 있는 내 부분 한거 채워야 해
    해당하는 token usage final commit id 알려줘
    ```
17. [10-17, PR #6 review] "지금 올라온 다른 팀원의 PR 매우 간단한 작업이라고 해서 검토하고 큰 문제 없으면 바로 머지 하라고 하게 하는데 PR 리뷰 올라온거 한줄 코멘트만 작성해줘 수정할거 없으면 그냥 진행해도 될거 같다고 남겨줘"
18. [10-17, PR #6 review] "제 PR #5도 같은 두 파일을 고치고 있어서, #5와 #6 중 먼저 머지되는 쪽 다음에 다른 쪽이 다시 충돌을 풀어야 해요. 이것도 포함해줘"
19. [10-17, PR reviews] "다른 PR 올라온거도 검토해줘"
20. [10-18, P11 features] "feature extraction 현재 프롬프트가 어떻게 돼?"
21. [10-18, P11 features, with a link to the team repository]
    ```text
    메뉴 feature extraction 현재 방법 보다 더 좋은 방법을 찾으려고 하는데
    어떻게 하는게 좋을까?
    정의 자체는 그대로 0~1사이의 값으로 음식을 고를 확률로 하려고 하는데
    이 값을 어떻게 구하고, 검증은 또 어떻게 하지 ? 정해진 데이터 셋이 없어서 너무 어려워
    ```
22. [10-18, P11 features]
    ```text
    현재 set menu 처리 어떻게 해?
    새 feature 정의 할떄 set menu 여부를 넣으면 구현이 어떻게 바뀌어야 하지?
    당장 변화를 주지 말고 확인만 해줘
    ```
23. [10-18, P11 features]
    ```text
    세트의 정의는 메인메뉴가 2개이상인거

    [pasted: the 33 v2 features, Spicy … Meal variety]

    이렇게 바꾸려고 하려고
    ```
24. [10-18, P11 features] "세트 메뉴면 쪼개는 상태인데 나눌때 세트 였다면 meal variety 1.0으로 하고 아니면 그냥 0으로 하고 해서 둘이 구분되게 , 즉 돈가스 단일 메뉴와 세트 메뉴에 있었던 돈가스와 구분되게 하려고 해"
25. [10-18, P11 features]
    ```text
    feature extraction 현재 프롬프트가 어떻게 돼?

    이거 답변으로 준게 전부야?
    이거만 보고 점수 매긴 파일이 다 형성 되는거야?
    ```
26. [10-18, P11 features] "더 자세히 보여줘 prompt 예시 그자체를"
27. [10-18, PR #5] "내가 올렸던 PR close 할수 있나?"
28. [10-18, PRs #10, #11]
    ```text
    pull request 새로 올라온거 확인하고 아주 간단하게 리뷰달아줘
    추가할거 없으면 okay라고만 남길거야
    지금 red1108이랑 작업한 부분이 feature 쪽이라 내거 PR 올렸던거도 이거 바탕으로 어떻게 해야할지 알려줘
    ```
29. [10-18, PR #5] "#5를 머지해줘"
30. [10-18, PRs #10, #11] "그럼 머지 순서가 어떻게 돼?"
31. [10-18, PR #10] "#10 한번도 리뷰달아줘 #11은 okay 달았어"
32. [10-18, PR #11] "#11 마지막거만 남겨줘 #10은 그대로 둬"
33. [10-19, PRs #10, #11] "pr업데이트함 리뷰 머지 ㄱㄱ 라고 민규가 보냈는데 확인해줘"
34. [10-19, PR #11] "앞으로는 새날짜만 나올거니까 그냥 v2 쓰면 되는거 아니야?"
35. [10-19, PR #11] "더 많이 덮는 쪽으로 해달라고 코멘트 달아줘"
36. [10-19, PR #11] "아 근데 ㅇ미 고정 메뉴가 있어서 새로운 날짜 해도 무조건 v1 이 존재하나?"
37. [10-21, PR #12] "빠르게 PR 리뷰해줘"
38. [10-21, PR #12] "머지해줘"
39. [10-23, session export, with the exporter tutorial PDF] "이거 진행해줘 내가 해야하는 부분 있으면 알려줘"
40. [10-23, this report, with a link to this page] "방금 한걸 바탕으로 내가 한 부분에 대해서 collaboration report 작성해줘"

## Mingyu Lee (Codex)

From the exported Codex session (prompts from 10-19 to 10-23). Links, a pasted server-access email and account names are left out in square brackets.

1. [10-19, PRs #10 and #11] "There have been a lot of changes. Pull the latest MVP branch and check the two PRs as well."
2. [10-19, midterm slides] "Can you access this? [link to the slides] It is the "Metchu! Team 11 Midterm Presentation (draft)" slide deck in the shared drive for my [email] account."
3. [10-19, midterm slides] "You need editing access."
4. [10-19, midterm slides]
   ```text
   Update slides 6, 7, 8, and 9 to reflect the latest state, including the current PRs. **Technical Depth (1/2): Question Engine, Technical Depth (1/2): Question Engine, Technical Depth (2/2): Feature Extraction, Technical Depth (2/2): Feature Extraction. Check the comments our teammates left there as well.**
   ```
5. [10-21, midterm slides] "What does "Feature collisions (Δ ≤ 0.05) → targeted human ratings" mean in our presentation?"
6. [10-21] "Pull the latest changes."
7. [10-21, DT engine] "What is the stopping condition for our decision tree right now?"
8. [10-21, DT engine] "What is EVSI?"
9. [10-21, DT engine] "Then how exactly is utility defined and calculated in our code? Explain it using actual food examples."
10. [10-21, DT engine] "Why are you making the explanation so complicated? So a higher value means a higher score based on the answers received so far, right?"
11. [10-21, DT engine] "What is that formula?"
12. [10-21, DT engine] "So it is just a dot product."
13. [10-21, set menus] "How are we handling cases with two menu items, such as pork cutlet and curry udon, right now?"
14. [10-21, set menus] "Are you saying that we currently split the two items and show only one of pork cutlet or curry udon when recommending?"
15. [10-21, feature research] "How can we reduce LLM calls right now?"
16. [10-21, feature research] "[link to food2vec on Devpost] Research food2vec."
17. [10-21, feature research] "Menu item → recipe → vector. Could we apply this to our project, which uses Korean dishes and Korean menu titles? Think about our goal. Do not get caught up in methods and technology. The goal is to recommend food the user wants to eat using only a few questions."
18. [10-21, feature research] "But are we going to use food embeddings or not? If we do, could we work backward mathematically in the embedding space to generate questions? Keep multiple approaches open and think it through."
19. [10-21, feature research] "We need to get it right with as few questions as possible."
20. [10-21, feature research] "Forget what we have done so far. Let us scrap it all and think about it from the beginning."
21. [10-21, feature research] "How would you solve this problem?"
22. [10-21, feature research] "How are you going to build the food embeddings?"
23. [10-21, feature research] "How exactly would you create embeddings from the dish, main ingredients, cooking method and texture, taste, and serving format?"
24. [10-21, feature research] "Can you test it quickly? Do not install it on my Mac."
25. [10-22, feature research] "What do you think the problem is?"
26. [10-22, feature research] "Then how will you build that preference model? Connect it to the embeddings and quickly test whether it actually solves the problem. Do not install it on my Mac."
27. [10-22, GPU server] "[pasted: an email with GPU server access details] Connect here and check GPU usage."
28. [10-22, GPU server] "We are using the GPUs for several projects right now. How are the folders organized?"
29. [10-22, feature research] "Good. Then create a separate folder inside metchu-feature-lab and do the research there. Now that we have four GPUs, we should be able to test with fewer constraints."
30. [10-22, feature research] "Show me all 20 conditions. We need to know where and why it failed."
31. [10-22, feature research] "Then try describing the foods in very, very fine detail. Change the scoring method too. For example, cover different recipe variants, typical serving sizes, and taste, including differences between recipes or variants. What else should we investigate? Then we would extract features from that information."
32. [10-22, feature research] "Continue."
33. [10-22, feature research] "If we include the ingredients and recipe, we can infer properties such as whether it is spicy from the ingredient proportions."
34. [10-22, feature research] "Try that and validate it."
35. [10-22, feature research] "Do not overdo the testing. Getting useful results right now matters most. Do not waste time."
36. [10-23, feature research] "What do you mean by matching? Whether you use gochujang or chili powder, spicy is spicy. Extracting features is the whole point for us."
37. [10-23, feature research] "That is what I am asking you to try."
38. [10-23, feature research] "Why do the values have so little flexibility? They are only 0, 0.5, and 1. Sigh..."
39. [10-23, feature research, on a quoted line of the agent's reply: "다만 비빔국수의 온도처럼 의미상 오류는 아직 남아 있어."] "Why do you think errors like that happen?"
40. [10-23, feature research] "No, you should explain the recipe in sequence, break it into appropriate stages, infer the state of the dish and its ingredients at each stage, and then think about what the finished dish will be like. Consider the intended character of the dish too."
41. [10-23, feature research] "Could curry be considered somewhat soupy too...?"
42. [10-23, feature research] "Since we record the mean and standard deviation anyway, cases like curry should naturally be handled too."
43. [10-23, feature research] "Explain the current feature extraction process."
44. [10-23, feature research] "You could use common sense to think about how much the dish itself varies and then estimate its standard deviation."
45. [10-23, feature research] "Think about what my goal is. Stop getting stuck on tiny details and use your judgment to carry out the research."
46. [10-23, feature research] "Should we not first make sure the features are extracted well? If we blindly optimize only the number of questions, we will end up reducing that number without caring about accuracy."
47. [10-23, feature research] "And why is it violating the constraints? Is that a limitation of the model?"
48. [10-23, feature research] "Then try Gemini."
49. [10-23, feature research] "dd"
50. [10-23, feature research] "No, that level of usage is fine. Show me the results of the run in a table."
51. [10-23, feature research] "That looks decent. Assuming we process 500 foods, calculate in advance whether the free model can handle the token requirements."
52. [10-23, feature research] "Why can you not check AI Studio? Open the in-app browser and I will log in."
53. [10-23, feature research] "Sigh... I told you not to use the [other] account."
54. [10-23, feature research] "I am telling you, it is the [email] account."
55. [10-23, local test app] "Start a localhost app so I can test the algorithm using this improved database."

## Seungho Lee (Claude Code)

From the exported Claude Code session; Iteration 2 prompts are from 10-16 and 10-17 (the export covers 10-01 to 10-17). An API key pasted into one prompt is removed.

1. [10-16, P3/P4, PR #6] "api를 openrouter 키로 바꿔야 해. openrouter api 키는 github의 secrets에 등록해놨는데 어떻게 쓸 수 있는지 모르겠고, 우리의 llm question engine에서 어떤 모델을 사용하는 게 좋을지, 그리고 사용 가능한 예산이 100$라 한 프로젝트동안 이걸 전부 쓴다면 너무 적을지? 어떻게 적절히 써야할지도 분석해줘."
2. [10-16, P3/P4, PR #6]
   ```text
   feat: Change LLM API to OpenRouter API, feat: Prompt engineering for LLM question engine
   (to prevent duplicate questions)  이거 두 개를 진행할 브랜치를 만들고, 거기서 진행하면 될 거 같아. 브랜치 이름 뭘로 할까?
   ```
3. [10-16, P3/P4, PR #6] "feat/p19-engine-ui-wiring 원래 이런 식으로 이름을 붙였는데, 이게 iteration1의 p19였고 이번 iter2도 번호를 p1부터 새로 붙여 버렷어. 어카지?"
4. [10-16, P3/P4, PR #6] "근데 보통 iteration이 넘어갓을 때 p 넘버링을 새로 하는 게 일반적임?"
5. [10-16, P3/P4, PR #6] "feat/i2-p5-llm-openrouter-prompt 로 가자. 진행해."
6. [10-16, P3/P4, PR #6] "feat/i2-p3-p4-llm-openrouter-prompt"
7. [10-16, P3/P4, PR #6] "github의 secrets사용하게 할 방법 없음?"
8. [10-16, P3/P4, PR #6] "음 일단 env에 넣어줘. api 키: [OpenRouter key removed]"
9. [10-16, P3/P4, PR #6] "ㅇㅇ. 그럼 이제 prompt engineering 해야 하는데, 목표는 중복, 유사 질문이 안나오게 하면서 현재의 질문 성능을 유지하거나 발전시키는 거야."
10. [10-16, P3/P4, PR #6] "잠깐, 100$가 한 학기동안 써야하는 거라 그렇게 여유있지 않은데, 혹시 claude api를 사용할 방법 잇어?"
11. [10-16, P3/P4, PR #6] "오키. 규모만 좀 줄이고 판정도 직접 읽어서 예산 아끼게 해줘."
12. [10-16, P3/P4, PR #6] "일단 push하고, PR은 아직 어느 브랜치로 할지 못 정해서, 내용만 미리 준비해줘."
13. [10-16, P3/P4, PR #6] "mvp로 pr해줘"
14. [10-17, PR #9 review] "pr #9 리뷰해줘."
15. [10-17, PR #9 review] "조금 더 간략하게 정리해줘"
16. [10-17, PR #9 review] "2번은 무슨 뜻이지?"
