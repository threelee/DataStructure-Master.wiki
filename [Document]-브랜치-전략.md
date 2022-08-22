# 브랜치 전략 설명

![브랜치전략(1)](https://user-images.githubusercontent.com/93778192/185773252-f010d735-3428-4c8c-8642-27edc385ba58.png)

GIT FLOW 전략을 간소화하여 사용함.
배포용 프로그램의 손상을 방지하기 위해 Master branch의 하위에 별도의 Develope branch를 두는 GIT FLOW 전략을 채택함.
Master branch를 하나 생성한 다음, Master Branch에서 Develope branch로 뻗어나오게 됨.
Develope branch에서는 각 팀원들의 개발 branch를 생성함으로써 3개의 세부 branch를 생성함.
팀원 별 세부 branch에서 개발된 코드들은 Develope branch에서 병합하고, 이 코드를 Master branch로 병합함으로써 배포함.

# 브랜치 구조

## **1. Master Branch**

**Release(배포)출시 할 수 있는 브랜치**

최종 배포(Release) 이력을 관리하기 위한 최상위 브랜치입니다.**배포 가능한 상태**만을 관리합니다.

## **2. Develop Branch**

**다음 출시 버전을 개발하는 브랜치**

Master에서 분기되어 기능 개발을 위한 브랜치들을 병합하기 위해 사용 합니다.이 브랜치를 기반으로 개발을 진행. 즉, 모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 상태라면 develop 브랜치를 ‘master’ 브랜치에 병합(**merge**)합니다.

## **3. Feature branch**

**기능을 개발하는 브랜치 (Local)**

feature 브랜치는 새로운 기능 개발 및 버그 수정이 필요할 때마다 ‘develop’ 브랜치로부터 분기합니다. feature 브랜치에서의 작업은 기본적으로 공유할 필요가 없기 때문에, 주로 ***자신의 로컬 저장소에서 관리합니다.***


# 분기 기준
![데이터구조도](https://user-images.githubusercontent.com/93778192/185774355-aa1d0bc1-7712-4d84-a7e2-0858faf92221.png)

master에서 develop브랜치로 분기후 프로젝트의 진행 구조(단순, 선형, 비선형)기준으로 팀원 각각은 feat브랜치로 분기합니다. 각자의 기능이 구현되면 PR을 통해 merge합니다. 제품에 이상이 없으면 master 브랜치에 배포합니다.


# **네이밍 규칙**

- **master** (Main Branch)
- **develop** (Main Branch)
- **feat**/<Issue_number>/<Feature_name>

**ex)feat/<#9>/정수,실수 개발**

**#9내용 - 단순구조에 해당 하는 자료구조 구성**

## 참고 자료
https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html
