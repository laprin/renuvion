# GitHub에 이 프로젝트 저장하기

## 1. GitHub에서 새 저장소 만들기

1. [GitHub](https://github.com) 로그인 후 **New repository** 클릭
2. Repository name 입력 (예: `renuvion-microsite`)
3. **Public** 선택, **Create repository** 클릭
4. 생성된 페이지에 나오는 **저장소 URL** 복사  
   - HTTPS: `https://github.com/사용자명/저장소명.git`  
   - SSH: `git@github.com:사용자명/저장소명.git`

---

## 2. 터미널에서 Git 초기화 및 연결

프로젝트 폴더(이 파일이 있는 폴더)에서 실행:

```bash
# 이 폴더로 이동
cd "/Users/imac/Desktop/renuvion 복사완성본"

# Git 저장소로 초기화
git init

# 수정된 파일 모두 스테이징
git add .

# 첫 커밋 (또는 변경 사항 커밋)
git commit -m "리뉴비온 마이크로사이트: 히어로/햄버거/다국어 구조 통일 및 모바일 52vh 적용"

# GitHub 저장소 연결 (아래 URL을 본인 저장소 주소로 바꾸세요)
git remote add origin https://github.com/사용자명/저장소명.git

# 기본 브랜치 이름을 main으로 (필요 시)
git branch -M main

# GitHub에 올리기 (최초 1회)
git push -u origin main
```

---

## 3. 이미 원격(origin)이 있다면

```bash
cd "/Users/imac/Desktop/renuvion 복사완성본"
git add .
git commit -m "수정 내용 요약"
git push origin main
```

---

## 4. .gitignore (선택)

업로드 제외할 파일이 있으면 프로젝트 루트에 `.gitignore` 생성:

```
.DS_Store
*.log
node_modules/
.env
```

이미 `git add .` 한 뒤라면, `.gitignore` 추가 후 `git add .` → `git commit --amend` 또는 새 커밋 후 `git push` 하면 됩니다.
