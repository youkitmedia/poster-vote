# 포스터 동료평가 — Firebase + Vercel 배포 가이드

## 필요한 계정 (모두 무료)
- GitHub: https://github.com
- Vercel: https://vercel.com
- Firebase: https://firebase.google.com

---

## Step 1 — Firebase 프로젝트 설정 (10분)

### 1-1. 프로젝트 생성
1. https://console.firebase.google.com 접속
2. **프로젝트 추가** 클릭 → 이름 입력 (예: `poster-vote`)
3. Google 애널리틱스 비활성화 → **프로젝트 만들기**

### 1-2. Realtime Database 활성화
1. 좌측 메뉴 **빌드 → Realtime Database**
2. **데이터베이스 만들기** → 위치: `asia-southeast1` 선택
3. 보안 규칙: **테스트 모드** 선택 → 확인

### 1-3. Storage 활성화
1. 좌측 메뉴 **빌드 → Storage**
2. **시작하기** → 보안 규칙: **테스트 모드** → 위치: `asia-southeast1`

### 1-4. 웹 앱 등록 후 설정값 복사
1. 좌측 **프로젝트 설정 (⚙️)** → 스크롤 내려 **앱 추가 → 웹 (</>)**
2. 앱 닉네임 입력 (예: `poster-vote-web`) → **앱 등록**
3. 아래 5개 값을 복사해 두세요:
   ```
   apiKey: "AIza..."
   authDomain: "poster-vote.firebaseapp.com"
   databaseURL: "https://poster-vote-default-rtdb.asia-southeast1.firebasedatabase.app"
   storageBucket: "poster-vote.appspot.com"
   projectId: "poster-vote"
   ```

---

## Step 2 — GitHub에 올리기 (5분)

```bash
git init
git add .
git commit -m "포스터 동료평가 앱"
git branch -M main
git remote add origin https://github.com/YOUR_ID/poster-vote.git
git push -u origin main
```

---

## Step 3 — Vercel 배포 (3분)

1. https://vercel.com 접속 → **Add New Project**
2. GitHub 저장소 선택 (poster-vote)
3. **Deploy** 클릭 → 30초 후 URL 생성

---

## Step 4 — 앱에서 Firebase 연결 (2분)

1. 생성된 Vercel URL 접속
2. Firebase 설정 화면이 자동으로 뜸
3. Step 1-4에서 복사한 값 5개 입력 → **연결하기**
4. 브라우저에 자동 저장 (다음부터는 자동 연결)

---

## 수업 당일 흐름

| 단계 | 행동 | 반영 방식 |
|------|------|---------|
| 수업 전 | 교수자 탭 → 이미지 업로드 → 학번 입력 | Firebase Storage에 자동 저장 |
| 투표 시작 | 교수자가 **투표 시작** 클릭 | 모든 접속자 화면 자동 전환 |
| 학생 투표 | 학번 입력 → 작품 선택 → 제출 | Firebase DB에 실시간 저장 |
| 결과 공개 | 교수자가 **결과 공개** 클릭 | 모든 화면 자동으로 결과 표시 |

---

## Firebase 무료 한도 (Spark 플랜)

| 항목 | 무료 한도 | 수업 1회 예상 사용량 |
|------|---------|-----------------|
| Storage 저장 | 1 GB | ~150 MB (30장 기준) |
| Storage 다운로드 | 10 GB/월 | ~4.5 GB |
| Realtime DB 저장 | 1 GB | ~1 MB |
| 신용카드 | 불필요 | — |

---

## 교수자 비밀번호
기본값: **1120** (index.html 내 `const ADMIN_PW='1120'` 수정 가능)

