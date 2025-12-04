# 수사의뢰용 행정조사 보고서 작성 가이드

국민건강보험공단 요양기관지원실 행정조사부 전문조사관을 위한 웹 기반 가이드입니다.

## 📖 프로젝트 소개

이 웹 애플리케이션은 불법개설기관 조사를 위한 행정조사 결과보고서를 수사기관 제공 목적으로 재구성하는 방법을 안내하는 인터랙티브 가이드입니다.

## 🎯 주요 기능

- **핵심 원칙**: 행정조사와 수사의뢰 보고서의 차이점 비교
- **법적 근거**: 의료법 제33조 각 항목별 상세 해설
- **보고서 전환 절차**: 4단계 프로세스 안내
- **작성 체크리스트**: 필수 구성요소 점검
- **참고사례**: Good vs Bad 예시 비교

## 🚀 GitHub Pages로 배포하기

### 1단계: GitHub 저장소 생성

1. **GitHub 계정 로그인**
   - [GitHub](https://github.com)에 로그인합니다
   - 계정이 없다면 회원가입을 진행하세요

2. **새 저장소 만들기**
   - 우측 상단의 `+` 버튼 클릭 → `New repository` 선택
   - Repository name: `investigation-report-guide` (또는 원하는 이름)
   - Public 선택 (GitHub Pages는 Public 저장소에서만 무료)
   - ✅ `Add a README file` 체크 해제 (이미 만들었으므로)
   - `Create repository` 버튼 클릭

### 2단계: 파일 업로드

1. **파일 업로드 방법 1 - 웹 인터페이스 (초보자 추천)**
   - 생성된 저장소 페이지에서 `uploading an existing file` 클릭
   - 다운로드한 `index.html` 파일을 드래그 앤 드롭
   - `README.md` 파일도 함께 업로드
   - 하단에 `Commit changes` 버튼 클릭

2. **파일 업로드 방법 2 - Git CLI (개발자용)**
   ```bash
   # 저장소 클론
   git clone https://github.com/YOUR_USERNAME/investigation-report-guide.git
   cd investigation-report-guide
   
   # 파일 복사
   cp /path/to/index.html .
   cp /path/to/README.md .
   
   # Git에 추가 및 커밋
   git add .
   git commit -m "Initial commit: Add investigation report guide"
   git push origin main
   ```

### 3단계: GitHub Pages 활성화

1. **Settings 이동**
   - 저장소 페이지 상단의 `Settings` 탭 클릭

2. **Pages 설정**
   - 왼쪽 사이드바에서 `Pages` 클릭
   - Source 섹션에서:
     - Branch: `main` (또는 `master`) 선택
     - Folder: `/ (root)` 선택
   - `Save` 버튼 클릭

3. **배포 확인**
   - 몇 분 후 상단에 초록색 배너가 나타납니다
   - "Your site is live at https://YOUR_USERNAME.github.io/investigation-report-guide/"

## 🌐 접속 URL

배포 완료 후 다음 URL로 접속할 수 있습니다:

```
https://YOUR_USERNAME.github.io/investigation-report-guide/
```

- **핸드폰**: 모바일 브라우저에서 위 URL 입력
- **노트북/PC**: 크롬, 엣지, 사파리 등 모든 브라우저에서 접속 가능

## 📱 모바일 최적화

- 반응형 디자인으로 모든 화면 크기에 최적화
- 터치 인터페이스 지원
- 탭 네비게이션 및 아코디언 메뉴 제공

## 🛠 기술 스택

- **HTML5**: 구조 및 콘텐츠
- **Tailwind CSS**: 스타일링 (CDN)
- **Vanilla JavaScript**: 인터랙션 및 동적 기능
- **Pretendard 폰트**: 한글 가독성 최적화

## 📝 업데이트 방법

내용을 수정하려면:

1. GitHub 저장소에서 `index.html` 파일 클릭
2. 연필 아이콘(Edit) 클릭하여 직접 수정
3. 또는 로컬에서 수정 후 다시 업로드
4. 변경사항은 자동으로 배포됩니다 (1-2분 소요)

## 🔒 보안 참고사항

- 실제 사건의 민감정보는 포함하지 마세요
- 예시는 가상의 시나리오를 사용했습니다
- 내부용이라면 Private 저장소 사용을 고려하세요 (유료)

## 📞 문의 및 지원

문제가 발생하거나 개선 사항이 있다면:
- GitHub Issues 탭에서 이슈 등록
- 또는 담당자에게 직접 연락

## 📄 라이선스

내부 업무용 자료입니다. 외부 공유 시 주의하세요.

---

**제작**: 국민건강보험공단 요양기관지원실 행정조사부  
**최종 수정**: 2025년 12월 4일
