# AI Collaboration Report – Iteration 2 – Prompt Log

Input prompts sent during Iteration 2 (2026-10-09 ~ 2026-10-23), quoted verbatim and not cleaned up. Agent replies are not included. Back to [[AI Collaboration Report – Iteration 2]].

Each member exports their sessions with the course [session exporter](https://github.com/snuhcs-course/session-exporter), removes keys and personal data, and pastes the prompts under their name as `[MM-DD, PR or branch] "prompt"`.

## Bonjae Ku (Claude Code)

_(to be filled)_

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

_(to be filled)_

## Seungho Lee (Claude Code)

_(to be filled)_
