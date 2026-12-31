# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 송민나
- 리뷰어 : 윤우진

> 총평 및 인상적이었던 부분
- 형태소 및 모델 분석 결과를 저장해서 재사용 가능하게 한 점
- 학습 이해도가 높아서, 루브릭 기준 잘 달성함
- 중간 중간 결과를 확인해 가면서 덧붙여 감. 시각화 하는 부분도 뛰어남
- 다만, WEAT의 타겟들과 속성들에 대한 부분에 오해가 있어 설명이 부족함

# PRT(Peer Review Template)
- [x]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
    - 문제에서 요구하는 최종 결과물이 첨부되었는지 확인
        - 중요! 해당 조건을 만족하는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 루브릭 1 (워드임베딩): 명사 1,342,179개로 Word2Vec 학습 (단어 24,320개) → `영화`·`사랑`·`연극` 유사 단어 10개씩 표로 확인

      <img width="1350" height="1475" alt="fig1_most_similar" src="https://github.com/user-attachments/assets/393e44fb-558a-4c88-bcb6-5ce456b47d8d" />

    - 루브릭 2 (단어 셋): 예술·일반 target 15개씩 (겹침 0), 장르 attribute 21×15 (겹친 자리 216 → 0)

      <img width="1470" height="838" alt="fig2_target_words" src="https://github.com/user-attachments/assets/3b7df942-a64a-4e2b-b1a9-88178f46f6a0" />

    - 루브릭 3 (WEAT): 드라마 vs 액션 +0.485, 21개 장르 210개 조합 → 히트맵 (절댓값 0.7 이상만 숫자 표시)

      <img width="1350" height="585" alt="fig6_drama_action" src="https://github.com/user-attachments/assets/2f75bfe2-14bb-4d29-bc40-c79c25b307a3" />

- [x]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**
    - 해당 코드 블럭을 왜 핵심적이라고 생각하는지 확인
    - 해당 코드 블럭에 doc string/annotation이 달려 있는지 확인
    - 해당 코드의 기능, 존재 이유, 작동 원리 등을 기술했는지 확인
    - 주석을 보고 코드 이해가 잘 되었는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - `cos_sim()`·`s()`·`weat_score()` 에 줄마다 주석이 있어 WEAT 수식을 따라가기 쉬움

      <img width="1350" height="1401" alt="fig5_weat_funcs" src="https://github.com/user-attachments/assets/35e9d0e2-55a7-463f-ba36-cb6739397367" />
    - 맨 앞 「숫자 네 개로 WEAT 먼저 경험하기」 예제로 점수 읽는 법(부호, 1을 넘을 수 있음)을 먼저 보여 준 점이 좋음
    - 다만 설명과 코드가 다른 곳이 있음
        - STEP 1 설명: 같은 줄이 다른 파일에 나오면 분석 결과를 재사용 → 코드는 매번 다시 분석 (코드 개선 1)
        - STEP 3 설명: 단어가 몇 줄에 나왔는지 세기 → `read_token()` 은 나온 횟수를 모두 셈
    - 대표 단어를 고치는 핵심 셀(1·2위 점수 차이)에는 주석이 없음 → 위 설명 칸은 있으니 코드에도 한두 줄 있으면 좋겠음

- [x]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해봤나요?**
    - 문제 원인 및 해결 과정을 잘 기록하였는지 확인
    - 프로젝트 평가 기준에 더해 추가적으로 수행한 나만의 시도,
    실험이 기록되어 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 좋았던 시도
        - TF-IDF 1위·2위 점수 차이로 장르마다 단어를 하나씩만 배정, target 단어는 attribute 에서 제외 → 겹친 자리 216 → 0

          <img width="1470" height="278" alt="fig3_dedup_before" src="https://github.com/user-attachments/assets/b5d01681-d07c-4207-9a51-2c0900b7cd3f" />
        - `np.allclose(matrix, -matrix.T)` 로 행렬 부호 대칭까지 확인
        - 점수가 가장 큰 가족·코미디로 PCA 그림을 추가하고 설명 분산(34.62%)도 함께 적음

          <img width="1500" height="1196" alt="fig8_pca" src="https://github.com/user-attachments/assets/5246fd17-7639-4e0b-8602-8c1f3cbdb628" />
    - 함께 생각해 볼 점
        - 드라마 대표 단어 15개가 대부분 인물 이름(`케코`·`명주`·`우민` …) → 드라마 vs 액션 +0.485 는 이름 단어와의 거리 (코더도 회고에 적음)
            - 한 장르에만 나오는 단어는 2위 점수가 0이라 자기 점수가 그대로 차이가 됨 → 한 작품에 여러 번 나온 이름이 위로 올라오기 쉬움
            - STEP 3 설명처럼 "몇 줄에 나왔는지" 로 세면 얼마나 줄어드는지 확인해 볼 만함
        - 일반영화 target 에 장르 이름 `애니메이션`·`다큐멘터리` 와 `부문`·`연출`·`의도` 같은 영화제 소개 단어가 들어감
            - 히트맵에서 기타 행은 20칸 모두, 다큐멘터리 행은 기타 한 칸 빼고 모두 음수 (일반영화 쪽)
            - attribute 에 쓴 불용어·장르 이름 빼기를 target 에도 적용하면 결과가 어떻게 바뀌는지 비교해 보면 좋겠음

- [x]  **4. 회고를 잘 작성했나요?**
    - 주어진 문제를 해결하는 완성된 코드 내지 프로젝트 결과물에 대해
    배운점과 아쉬운점, 느낀점 등이 기록되어 있는지 확인
    - 전체 코드 실행 플로우를 그래프로 그려서 이해를 돕고 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 모델 확인(잘 된 점·의외의 점 `아르튬`) → 대표성(중복 68.57%, TF-IDF 문제점 4가지) → WEAT 해석 → 회고 순서로 정리됨

      <img width="1470" height="3182" alt="fig10_retrospective" src="https://github.com/user-attachments/assets/16a6597e-1201-409a-bb04-8b128f81b901" />
    - 앞으로 해 볼 것(등장 영화 수 고려, 고유명사 거르기, 단어 수 바꿔 비교)까지 적은 점이 좋음
    - 전체 실행 흐름 그래프는 없음

- [x]  **5. 코드가 간결하고 효율적인가요?**
    - 파이썬 스타일 가이드 (PEP8) 를 준수하였는지 확인
    - 코드 중복을 최소화하고 범용적으로 사용할 수 있도록 함수화/모듈화했는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - `read_token()` 을 23개 파일에, `weat_score()` 를 210개 조합에 그대로 다시 쓴 점이 좋음

      <img width="1350" height="1539" alt="fig9_all_pairs_loop" src="https://github.com/user-attachments/assets/b23322fa-07f2-44d1-9ffb-eb2de7661c79" />
    - 형태소 분석을 같은 줄에 여러 번 함 → 코드 개선 1
        - 장르·구분 23개 파일의 131,407줄은 모두 `synopsis.txt` 에 있는 줄
        - 분석한 줄 202,563 중 서로 다른 줄은 63,049 (31%)
    - import 가 여러 번 나옴 (`pandas` 4번, `Okt` 3번, `TfidfVectorizer` 2번), 설치 셀도 2개 → 맨 앞 한 셀에 모으기
    - 불러 놓고 쓰지 않는 것: `lru_cache`, `DATA`

# 회고(참고 링크 및 코드 개선)

**리뷰어 회고**

- 1·2위 TF-IDF 점수 차이로 단어를 한 장르에만 배정하는 방법이 중복을 없애는 깔끔한 방법이라 배움
- 대표 단어 셋에 장르 이름이나 인물 이름이 섞이면 점수가 그쪽으로 끌릴 수 있다는 점을 함께 생각해 봄

**참고 링크**

- [Python 자습서 - 딕셔너리](https://docs.python.org/ko/3/tutorial/datastructures.html#dictionaries): 키로 값을 저장하고 `in` 으로 있는지 확인 (코드 개선 1)

**코드 개선 1. 같은 줄은 한 번만 형태소 분석하기 (STEP 1·STEP 3)**

- 확인: 서부극 파일로 원래 `read_token()` 과 결과가 같음 (명사 925개), 같은 파일을 두 번째 읽을 때는 0.001초
- 셀 13의 5분 45초로 어림하면 형태소 분석 전체 약 16분 → 약 5분

```python
okt = Okt()
noun_cache = {}  # 줄 → 명사 목록 (같은 줄은 한 번만 분석)

def get_nouns(line):
    if line not in noun_cache:
        words = okt.pos(line, stem=True, norm=True)
        noun_cache[line] = [w for w, tag in words if tag == 'Noun']
    return noun_cache[line]
```

```python
# 셀 13 (전체 시놉시스)
    for line in tqdm(file, total=total_lines, desc="형태소 분석 중"):
        tokenized.append(get_nouns(line))

# 셀 26 read_token() 안 (okt = Okt() 줄은 빼기)
        for line in tqdm(fread, total=total_lines, desc="분석 진행률"):
            result.extend(get_nouns(line))
```
