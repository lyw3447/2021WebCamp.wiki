# 웹 사이트 따라만들기 Project 개요


지금까지 내가 배운 내용들을 바탕으로, Spring Framework를 이용해 웹 사이트를 따라 만들어보려고 한다.


참고하는 웹 사이트는 '에브리타임' https://everytime.kr/ 으로, 대학생들이 많이 사용하고 있는 웹 서비스이다.



***



이 웹 서비스의 기능 중 내가 구현하고자 하는 것은 크게 세 가지 기능이다.

1. 회원가입 후 로그인을 통해 인증된 사람들에 한해 사용할 수 있음
2. 여러 종류의 게시판들이 카테고리별로 분류되어 보여짐
3. 사용자는 글 작성/수정/삭제 가능




그리고 임의로 어느 게시판을 정해 그 곳에서 글을 작성/수정/삭제/조회 기능을 만들고, 또 동일 웹 페이지의 한 쪽에는 다른 게시판에서 작성된 글 몇 가지씩 보이게 만들어 볼 계획이다.

STS 개발 툴을 이용해, 프로젝트를 만드는 것 부터 HTML, CSS, Database SQL문, MyBatis 연동 등 웹 서비스 개발을 하는 과정 하나 하나를 정리하고 기록할 예정이다.

 
***


대략적인 순서는 이렇다.

0. 계획 1/6
1. Spring MVC 프로젝트 생성 1/7
2. Database table 생성 (members, csee, popular, hot, class) 1/8
3. root-context.xml 설정 1/11
4. mybatis-config.xml 파일 생성 1/11
5. mapper 파일 생성 1/12
6. VO class 생성 1/13
7. DAO class 생성 1/14
8. interface 생성 1/15
9. ServiceImpl class 생성 1/15
10. Controller class 생성 1/18
11. 웹 페이지 layout, css, javascript 적용 1/19-21

---로그인기능 추가---

12. MyBatis Mapper XML file 생성 1/22
13. VO class 생성 1/22
14. DAO class 생성 1/22
15. ServiceImpl class 생성 1/25
16. Controller class 생성 1/25
17. 로그인 페이지 layout, css, javascript 적용 1/26-27
18. 로그인 interceptor class 생성 1/28
19. interceptor 설정 (xml file) 1/28
