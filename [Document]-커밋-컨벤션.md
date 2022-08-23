# 커밋 기준

1Action, 1Commit을 원칙으로 합니다.
ex)readme파일 생성, 단순구조의 <정수> 자료구조 컨텐츠 추가

1Action의 기준은 엄격하지 않으며 
지나치게 작은 단위 (문서 n줄 수정), 지나치게 큰 단위(하나의 구조 추가), 하나의 단위가 아닌 것(선형 구조의 배열, 연결리스트 추가)이라면 관계 없습니다.

★develop나 master 브랜치에는 직접 커밋하지 않고 머지만 진행합니다.

# 커밋 메세지 작성 가이드

- 0.원활한 의사소통을 위해 타입을 제외한 메세지는 한글로 작성합니다. (학습단계이므로 외국인과의 협업 가능성은 배제하였습니다.)
- 1.제목은 50자 이내로
- 2.제목 첫글자를 대문자로
- 3.제목 끝에 . 금지
- 4.제목은 "타입 : 메세지" 의 형식으로 작성 할 것
- 5.본문은 어떻게보다 무엇을, 왜에 맞춰 작성 할 것
- 6.이슈와 관련 있는 커밋의 경우 커밋의 끝 자리에 이슈번호 붙일 것
ex) Feat : 프로젝트 기반 파일 추가 #7

- 7.풀리퀘스트 머지시 발생 되는 커밋 메세지의 기본 값을 다음과 같이 수정할 것*
ex) Merge pull request #123 from someuser/somebranch(default) 
-> Merge : PR/#123 from 브랜치명

Github은 이와 같이 커밋 메시지에 #번호로 된 부분을 해당 Github 저장소의 이슈,풀리퀘스트 번호로 인식하고, 클릭할 수 있는 링크로 바꿔줍니다. 이것을 이용하면 Github의 이슈와 개발 내역 관리 기능을 활용할 수 있게 됩니다. #번호는 커밋 메시지 어디에 있어도 잘 인식되기 때문에 제목과 본문 중 어느 곳에 넣어도 상관 없지만, 제목을 위와 같이 적절히 포매팅 하는 것을 제안해 드립니다.

---

# 커밋  타입
- Feat : 새로운 기능 추가
- Fix : 버그 수정
- Design : 사용자 UI 디자인 변경
- Refactor : 코드 리팩토링
- Comment : 필요한 주석 추가 및 변경
- Docs : 문서 수정
- Rename : 파일 혹은 폴더명 수정 또는 이동
- Remove : 파일 삭제
- Merge : 브랜치 병합 (풀리퀘스트시에만 사용합니다.)

## 참고 자료
- https://udacity.github.io/git-styleguide/
- https://afsdzvcx123.tistory.com/entry/Git-4%EC%9E%A5-%EC%BB%A4%EB%B0%8B
- https://djkeh.github.io/articles/How-to-write-a-git-commit-message-kor/