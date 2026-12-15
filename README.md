# 내 공부방

사이트: https://hyey00n.github.io/study-room/

## 새 글 쓰기
1. `template.md` 내용을 복사한다.
2. `Add file > Create new file`에서 `notes/폴더명/파일명.md`를 만든다.
3. `title`, `date`, `category`를 바꾸고, `parent`에는 메뉴 이름을 그대로 적는다.
4. `Commit changes`를 누르면 잠시 뒤 사이트에 반영된다.

## 메뉴와 폴더

| 메뉴 (parent) | 폴더 |
| --- | --- |
| 컴퓨터 운용체제 | `notes/os` |
| 코딩 노트 | `notes/coding` |
| 파이썬 | `notes/python` |
| AI · RAG | `notes/ai-rag` |
| 데이터베이스 | `notes/database` |
| 웹 API | `notes/web-api` |

## 새 메뉴 만들기
`menus/`에 파일을 만들고 `title`, `nav_order`, `has_children: true`를 적는다.
