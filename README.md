# 🏫 신규 전입 교사를 위한 학교생활백서

> **GitHub Pages + 구글 스프레드시트 연동**으로 운영되는 스마트 매뉴얼 시스템

[![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-blue?logo=github)](https://yourusername.github.io/school-manual)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🌟 주요 특징

- ✅ **무료 호스팅**: GitHub Pages로 완전 무료
- ✅ **실시간 업데이트**: 구글 시트 수정 → 웹사이트 즉시 반영
- ✅ **협업 가능**: 여러 교사가 동시에 편집
- ✅ **모바일 최적화**: 스마트폰에서도 완벽 동작
- ✅ **검색 기능**: 원하는 내용을 빠르게 찾기
- ✅ **백업 자동화**: GitHub에서 버전 관리

## 🚀 5분만에 배포하기

### 1단계: 저장소 생성
```bash
# 이 저장소를 포크하거나 클론
git clone https://github.com/yourusername/school-manual.git
cd school-manual
```

### 2단계: GitHub Pages 활성화
1. GitHub 저장소 → `Settings` → `Pages`
2. Source: `Deploy from a branch`
3. Branch: `main` 선택
4. 📢 **완료!** `https://yourusername.github.io/school-manual` 에서 접속 가능

### 3단계: 구글 스프레드시트 설정
1. [구글 스프레드시트](https://sheets.google.com) 새 시트 생성
2. 아래 샘플 형식으로 데이터 입력
3. 시트 공유 설정: `링크가 있는 모든 사용자`
4. 웹사이트에서 시트 URL 입력 → `시트에서 불러오기`

## 📊 구글 스프레드시트 형식

```
[섹션],기본 업무 처리 방식
[하위섹션],업무 처리 순서
[타입],table
[헤더],단계,내용,담당자
1단계,업무 접수 및 검토,담당 교사
2단계,부장 승인,부장교사
3단계,교감 검토,교감
4단계,교장 최종 승인,교장

[하위섹션],일일 업무 체크리스트
[타입],list
출근부 확인 및 결석생 파악
하루 일정 확인 (행사 회의 등)
공문 확인 및 처리

[섹션],복무 결재라인
[하위섹션],휴가 신청
[타입],table
[헤더],휴가 종류,결재라인,신청 기한
연가 (1일),담당교사 → 부장 → 교감,3일 전
연가 (2일 이상),담당교사 → 부장 → 교감 → 교장,1주일 전

[하위섹션],품의서 결재라인
[타입],table
[헤더],금액 구간,결재라인,비고
10만원 이하,기안자 → 행정실(협조) → 부장(결재),부장 전결사항
10만원 초과 ~ 50만원 미만,기안자 → 행정실(협조) → 부장(검토) → 교감(전결),교감 전결사항
50만원 이상,기안자 → 행정실(협조) → 부장(검토) → 교감(검토) → 교장(결재),교장 결재 필요
```

### 📝 데이터 타입 설명
- `[섹션]`: 대분류 (예: 기본 업무 처리 방식)
- `[하위섹션]`: 소분류 (예: 업무 처리 순서)
- `[타입]`: 표시 형태
  - `table`: 표 형태
  - `list`: 목록 형태  
  - `highlight`: 강조 표시
- `[헤더]`: 테이블의 컬럼명 (table 타입에서만 사용)

## 🛠️ 관리 방법

### 📋 일상 업무
1. **구글 시트에서 직접 편집** (가장 추천)
2. **관리자 페이지** (`admin.html`) 이용
3. **JSON 파일** 직접 수정

### 🔄 업데이트 주기
- **매월**: 학사일정, 새 공문양식 추가
- **학기별**: 전체 매뉴얼 검토
- **연간**: 교육청 지침 변경사항 반영

### 👥 역할 분담
- **교무부장**: 전체 관리
- **부서별 담당자**: 해당 분야 업데이트
- **신규교사**: 사용 후 피드백

## 📁 파일 구조

```
school-manual/
├── index.html          # 메인 페이지
├── manual.html         # 매뉴얼 뷰어 (구글시트 연동)
├── admin.html          # 관리자 페이지
├── data/
│   └── manual-data.json # 기본 데이터
├── .github/
│   └── workflows/
│       └── deploy.yml   # 자동 배포 설정
└── README.md           # 이 파일
```

## 🔧 커스터마이징

### 🎨 디자인 변경
```css
/* manual.html의 <style> 섹션에서 수정 */
.section-header {
    background: linear-gradient(45deg, #your-color, #your-color2);
}
```

### 📱 기능 추가
```javascript
// manual.html의 <script> 섹션에서 기능 추가
function yourCustomFunction() {
    // 새로운 기능 구현
}
```

## 🚨 문제 해결

### Q: 구글 시트 연동이 안돼요
**A**: 시트 공유 설정을 `링크가 있는 모든 사용자`로 변경하세요

### Q: GitHub Pages가 업데이트되지 않아요  
**A**: 저장소 Settings → Pages에서 배포 상태를 확인하세요

### Q: 모바일에서 레이아웃이 깨져요
**A**: 브라우저 캐시를 삭제하고 새로고침하세요

## 🎯 추천 사용 시나리오

### 🌅 **아침 업무 확인**
```
스마트폰으로 접속 → 오늘 할 일 체크리스트 확인
```

### 📋 **급한 결재라인 확인**  
```
검색창에 "휴가" 입력 → 즉시 결재라인 확인
```

### ✏️ **매뉴얼 업데이트**
```
구글 시트 접속 → 내용 수정 → 자동 반영 완료
```

## 📈 성과 측정

- **접속률**: Google Analytics 연동 가능
- **사용성**: 교사 만족도 설문
- **효율성**: 문의 건수 감소율 측정

## 🤝 기여하기

1. 이슈 등록: 개선사항이나 버그 신고
2. 풀 리퀘스트: 새로운 기능 추가
3. 피드백: 실제 사용 후기 공유

## 📄 라이선스

MIT License - 자유롭게 사용, 수정, 배포 가능

## 👨‍💼 지원

- **이슈 등록**: [GitHub Issues](https://github.com/yourusername/school-manual/issues)
- **문의사항**: 학교 교무부로 연락

---

**🎉 이제 신규 교사들이 더 이상 헤매지 않을 거예요!**

[![스타 주기](https://img.shields.io/github/stars/yourusername/school-manual?style=social)](https://github.com/yourusername/school-manual/stargazers)