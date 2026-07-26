# 🍴 Gasan Mattzip Project (가산 맛집 프로젝트)

> **Gasan Mattzip Project**는 가산디지털단지 인근에서 일하거나 공부하는 사람들이 알고 있는 맛집을 공유하는 오픈 소스 프로젝트입니다. 각자 알고 있는 가산 인근 맛집 정보를 추가하고, 우리만의 가산 맛집 지도를 함께 만들어 보세요!

## 1. 프로젝트 소개

이 프로젝트는 가산 맛집 정보를 공유하는 동시에 GitHub의 Fork, Pull Request 과정을 학습할 수 있도록 설계되었습니다. 재미있게 즐기며 기여해 보세요!

## 2. 맛집 정보 형식

맛집 정보를 추가할 때 아래의 형식을 따라주세요. **Markdown** 파일을 사용하며, `data/` 디렉토리에 저장합니다.

### 2-1. 파일 이름 규칙

지하철역·출구 등 구역명을 기준으로 저장합니다.

- 예: `data/가산디지털단지역_1번출구.md`
- 예: `data/가산디지털단지역_5번출구.md`
- 예: `data/가산디지털단지역_9번출구.md`

### 2-2. 맛집 정보 예시

```markdown
### [맛집 이름]
- 📍 **위치:** 서울시 금천구 가산디지털1로 123
- 🍴 **메뉴 추천:** 제육볶음, 김치찌개
- ⭐ **평점:** 4.5/5
- 💬 **코멘트:** 점심시간에 직장인들이 많이 찾는 곳! 12시 전에 가야 안 기다려요.
```



## 3. 참여 방법

아래 단계를 따라 맛집 정보를 추가하고 PR(Pull Request)를 보내보세요! 처음 접하는 분들을 위해 아래 실제 맛집 예시를 기준으로 단계별로 설명합니다.

> 📍 예시로 추가할 맛집: **청년감자탕순대국 가산디지털단지점** (가산디지털단지역 9번출구 인근)

전체 흐름을 먼저 그림으로 보면, 원본 저장소 → 내 Fork → 내 로컬을 오가며 아래와 같은 순서로 진행됩니다.

```mermaid
flowchart LR
    UP[("🏠 원본 저장소<br/>(Organization)")]
    FK[("🍴 내 Fork 저장소<br/>(개인 계정)")]
    LOCAL[["💻 내 로컬 저장소"]]

    UP -->|"① Fork"| FK
    FK -->|"② git clone"| LOCAL
    LOCAL -->|"③ 맛집 정보 작성<br/>add · commit · push"| FK
    FK -->|"④ Pull Request"| UP
    UP -.->|"⑤ 강사 Merge 후<br/>Sync fork (선택, 3-7)"| FK
```



### 3-1. 프로젝트 Fork

1. 현재 화면은 **원본 저장소**입니다. 화면 오른쪽 상단, Star 버튼 왼쪽에 있는 **[Fork]** 버튼을 클릭합니다.
2. Owner와 Repository Name은 건들지 말고 그대로 둔 채, 우측 하단의 녹색 **[Create fork]** 버튼을 클릭합니다.
3. 잠시 기다리면 `https://github.com/본인아이디/gasan-mattzip-project` 형태로 내 계정에 저장소가 복사됩니다.



### 3-2. 저장소 클론

1. **반드시 원본 저장소가 아니라 3-1에서 만든 내 Fork 저장소 페이지**로 이동합니다. 주소창에 본인 아이디가 들어가 있는지 확인하세요. (원본 저장소를 그대로 클론하면 나중에 push 권한이 없어 5단계에서 막힙니다.)
2. 초록색 **Code** 버튼을 클릭하고 **HTTPS** 또는 **SSH** 탭에서 주소를 복사합니다.
3. 로컬 터미널(Git Bash 등)에서 아래 명령어를 실행합니다.
  ```bash
  # 1-1. HTTPS 주소 사용 -> https://로 시작함
  $ git clone https://github.com/본인아이디/gasan-mattzip-project.git
  # 1-2. SSH 주소 사용 -> git@로 시작함
  $ git clone git@github.com:본인아이디/gasan-mattzip-project.git

  # 2. 클론된 저장소로 이동
  $ cd gasan-mattzip-project
  ```



### 3-3. 맛집 정보 추가

이 맛집은 가산디지털단지역 **9번출구** 인근 맛집이므로, `data/가산디지털단지역_9번출구.md` 파일을 새로 만듭니다. (이미 해당 파일이 있다면 맨 아래에 이어서 추가하세요.)

```markdown
### 청년감자탕순대국 가산디지털단지점
- 📍 **위치:** 서울 금천구 가산디지털2로 166 105호, 106호
- 🍴 **메뉴 추천:** 순살해장국(11,000원), 묵은지해장국(11,000원)
- ⭐ **평점:** 4.5/5
- 💬 **코멘트:** 뼈다귀의 살을 바를 필요 없이 순살로 주기 때문에 깔끔하게 먹기 편합니다!
```



### 3-4. 변경 사항 커밋

```bash
# 3. 변경 사항 추가
$ git add data/가산디지털단지역_9번출구.md

# 4. 변경 사항 커밋
$ git commit -m "맛집 정보 추가 (가산디지털단지역_9번출구)"
```



### 3-5. 저장소로 푸시

```bash
# 5. 변경 사항 푸시
$ git push origin main
```

> 여기서 `origin`은 강사가 미리 준비한 저장소가 아니라 3-2에서 클론한 **나만의 Fork 저장소**를 가리킵니다. 즉, 원본 저장소가 아니라 내 Fork에만 반영됩니다.



### 3-6. Pull Request 보내기

1. 내 Fork 저장소(`https://github.com/본인아이디/gasan-mattzip-project`) 페이지로 다시 접속합니다.
2. push 직후라면 페이지 상단에 노란색 배너로 **[Compare & pull request]** 버튼이 자동으로 나타납니다. 안 보이면 상단의 **[Contribute]** 버튼을 누르고 **[Open pull request]**를 클릭하세요.
3. PR 작성 화면에서 다음을 확인합니다.
  - **base repository**: 원본 저장소(`20260728-saltlux-llm-agent-service-1st/gasan-mattzip-project`)의 `main`
  - **head repository**: 내 Fork의 `main`으로 설정되어 있는지 확인
  - **제목(Title)**: `맛집 정보 추가 (가산디지털단지역_9번출구)`
  - **내용(Description)**: 예) "가산디지털단지역 9번출구 인근 청년감자탕순대국을 추가했습니다."
4. 화면 하단의 초록색 **[Create pull request]** 버튼을 클릭하면 완료됩니다.
5. 이후 리뷰어(강사)가 확인 후 Merge하며, 리뷰 코멘트가 달리면 로컬에서 파일을 수정한 뒤 다시 `git add` → `git commit` → `git push origin main`을 실행하면 같은 PR에 자동으로 반영됩니다.



### 3-7. (선택) 병합된 변경 사항을 내 Fork에 반영하기

내 PR이 원본 저장소에 Merge되고 나면, 원본 저장소에는 내가 추가한 내용뿐 아니라 다른 학생들이 추가한 맛집 정보까지 함께 쌓입니다. 하지만 이 내용은 자동으로 내 Fork에는 반영되지 않으므로, 다음 실습 전에 아래 방법으로 내 Fork를 원본 저장소와 동일하게 맞춰두는 것이 좋습니다.

> 첫 번째 방법은 GitHub 웹 UI만으로 끝나 가장 간편하고, 두 번째 방법은 `upstream` 원격 저장소를 직접 등록해보며 원격 저장소 개념을 한 번 더 익힐 수 있습니다. 시간이 된다면 두 번째 방법도 함께 연습해보길 권장합니다.

#### 3-7-1. 첫 번째 방법: GitHub 웹 화면에서 동기화

1. 내 Fork 저장소 페이지 상단에 "This branch is N commits behind ...:main" 문구와 함께 **[Sync fork]** 버튼이 나타납니다. 이 버튼을 클릭합니다.
2. 펼쳐진 화면에서 **[Update branch]** 버튼을 클릭하면, 내 Fork의 `main`이 원본 저장소의 `main`과 동일한 상태로 업데이트됩니다.
3. 로컬 저장소에도 반영하려면 아래 명령어를 실행합니다.

```bash
$ git pull origin main
```

#### 3-7-2. 두 번째 방법: 커맨드라인에서 upstream으로 직접 동기화

1. 원본 저장소를 `upstream`이라는 이름으로 등록합니다. (최초 1회만) 여기서 `upstream`이란, 원본 저장소를 가리키는 이름입니다.

```bash
# 현재 내 로컬 Git에 upstream이라는 이름으로 원본 저장소를 추가
$ git remote add upstream https://github.com/20260728-saltlux-llm-agent-service-1st/gasan-mattzip-project.git
```

2. 원격 저장소 목록을 확인합니다.

```bash
# 현재 로컬 저장소에 등록된 원격 저장소 목록과 그들의 URL을 확인
$ git remote -v
# origin    https://github.com/본인아이디/gasan-mattzip-project.git (fetch)
# origin    https://github.com/본인아이디/gasan-mattzip-project.git (push)
# upstream  https://github.com/20260728-saltlux-llm-agent-service-1st/gasan-mattzip-project.git (fetch)
# upstream  https://github.com/20260728-saltlux-llm-agent-service-1st/gasan-mattzip-project.git (push)
```

3. 원본 저장소의 최신 변경 사항을 가져와 로컬 `main`에 병합합니다.

```bash
# 원본 저장소의 최신 변경 사항을 가져와 로컬 `main`에 병합
$ git fetch upstream
# 로컬 main 브랜치로 이동
$ git checkout main
# 원본 저장소의 main 브랜치를 로컬 main 브랜치에 병합
$ git merge upstream/main
```

4. 병합된 최신 상태를 내 Fork(`origin`)에도 반영합니다.

```bash
# 내 Fork의 main 브랜치를 원격 main 브랜치에 푸시
$ git push origin main
```



## 4. 기여 가이드

- 누구나 자유롭게 기여할 수 있습니다.
- PR 제목에 간단한 설명을 적어 주세요. 예: `맛집 정보 추가 (가산디지털단지역)`.
- 하나의 PR에는 **한 구역의 맛집 정보**만 추가해주세요.



## 5. 우리 프로젝트에 기여하는 첫 걸음!

이 프로젝트는 초보자와 오픈 소스 입문자를 위한 공간입니다. **Fork**, **Pull Request** 과정을 배우면서 가산 맛집 정보도 공유하고, 즐겁게 협업을 경험해 보세요. ❤️

## 6. 문의

- 질문이나 아이디어가 있다면 [Issues](https://github.com/20260728-saltlux-llm-agent-service-1st/gasan-mattzip-project/issues)를 활용해주세요!

