## 브랜치 종류
- main: App Store에 배포되는 안정적인 버전
- develop: 모든 기능 개발 및 통합이 이루어지는 주 개발 브랜치
- release: TestFlight에 배포하기 위한 최종 테스트와 버그 수정을 위한 브랜치
- feature: 새로운 기능 개발을 위한 브랜치
- hotfix: App Store에 배포된 앱의 긴급 버그 수정을 위한 브랜치

## 브랜치 네이밍
- feature/이슈번호

## 커밋 메세지
- Feat - 새로운 기능 추가  
- Add - 라이브러리 추가, 에셋 추가  
- Chore - 코드 수정, 내부 파일 수정
- Remove - 코드, 파일 삭제  
- Fix - 버그 수정  
- Docs - 문서 수정 (README 등)
- Style - 코드 스타일 수정  
- Refactor - 디자인 패턴, 아키텍쳐 등 리팩토링  
- Test - 테스팅 코드 작성  
- Setting - UI, 기능 외의 설정 파일 추가 / 수정  
- Release - Appstore 배포

## 커밋 메시지 예시
```
[Feat] #16 - 엄청난 기능 구현
[Fix] #23 - 큰일 날뻔한 버그 수정
[Release] version 1.0.0
```
