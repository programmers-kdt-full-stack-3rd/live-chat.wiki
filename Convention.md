## 네이밍 규칙

- 함수명, 변수명 : `camelCase`
- 클래스, 컴포넌트 : `PascalCase`
- 상수 : `UPPERCASE_SNAKE_CASE`
- 이미지 이름 : '형태_의미_상태' 순서
  - `btn_register_on.png`
  - `btn_register_off.png`

참고 : [협업 협업을 위한 코드컨벤션 설정하기](link-to-coding-convention)

## Commit 컨벤션

| Type       | 내용                                                               |
|------------|--------------------------------------------------------------------|
| ✨ [feat]   | 새로운 기능 추가                                                   |
| 🐛 [fix]    | 버그 수정                                                         |
| ♻️ [refactor]| 코드 리팩토링                                                    |
| 💄 [style]  | 코드 의미에 영향을 주지 않는 변경사항 (형식 지정, 세미콜론 누락 등) |
| 📝 [docs]   | 문서의 추가, 수정, 삭제                                           |
| 📦 [resource]| 코드와 상관 없는 이미지 리소스 추가                               |
| 🚨 [test]   | 테스트 추가, 수정, 삭제 (비즈니스 로직에 변경 없음)               |
| 🚀 [chore]  | 기타 변경사항 (빌드 부분 혹은 패키지 매니저 수정사항)             |

**Commit 예시**

- ✨ [feat] #5 : 로그인 기능 추가
- 📝 [docs] #noissue : Update README.md

## Branch 컨벤션

- **Branch 이름**: `feat/${영역}-${대분류}-${중분류}-${소분류}`
  - 소분류는 optional! 필요하면 추가해요.
  - snake_case로 작성해요.
  - 예시) `feat/FE-home-main`
