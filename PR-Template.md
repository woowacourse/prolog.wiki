# PR 제목 양식
`[이슈유형]/#[이슈번호] [브랜치명]`

ex) Feature/#1132 불필요해진 작업 내용 제거

# 현재 사용 중인 PR Template

```markdown
## #️⃣연관된 이슈

> 연관된 이슈 번호를 모두 작성해주세요
>
> ex) #이슈번호, #이슈번호

## 📝작업 내용

> 이번 PR에서 작업한 내용을 간략히 설명해주세요(이미지 첨부 가능)

## 💬리뷰 요구사항(선택)

> 리뷰어가 특별히 봐주었으면 하는 부분이 있다면 작성해주세요
>
> ex) 메서드 XXX의 이름을 더 잘 짓고 싶은데 혹시 좋은 명칭이 있을까요?

```

# Github Repository에 PR 템플릿을 적용하는 방법

프로젝트의 .github 폴더 내에 PULL_REQUEST_TEMPLATE.md 파일을 생성한 뒤, 사용하고자 하는 템플릿 양식을 작성해준다.

![image](https://user-images.githubusercontent.com/81465068/236804342-bfc3d160-1259-4fe2-a200-4ccb13424d0b.png)

템플릿이 성공적으로 적용되었다면, 새 Pull Request를 만들 때 작성한 PR 양식이 설정된다.

![image](https://user-images.githubusercontent.com/81465068/236804612-636bbfdb-22d8-4d00-bdf2-43bd987c8f93.png)
