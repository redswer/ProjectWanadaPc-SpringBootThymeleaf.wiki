# 📌 Index
 - コミュニティバナーをクリックすると、記事のリスト（番号とタイトル）が表示され、クリックすると詳細内容と「一覧へ戻る」ボタンが表示されます。「一覧へ戻る」ボタン押 
   すと、再び全体のリストに戻ります。
 - 会員登録してログインすると、ユーザー名が表示され、投稿ボタンをクリックして記事を作成できます。
 - 記事を登録することができ、またキャンセルも可能です。自分が登録した記事は編集や削除ができます。
 - 記事編集が完了した際には「編集完了」のメッセージが表示され、失敗した場合には「登録失敗」と表示されます。また、削除が完了すると「削除完了」のメッセージが表示れ、 
   失敗した場合は「失敗」と表示されます。

### 💻 code
<details>
<summary>Header (Util/header.html)</summary>

```html

<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <div class="board_detail_body">
		<th:block th:replace="Util/header :: header"></th:block>
        <main class="board_detail_main">
            <h1>게시판 상세보기</h1>
            <table class="board_detail_table">
                <tr>
                    <th>번호</th>
                    <th>제목</th>
                    <th>작성자</th>
                    <th>작성일</th>
                    <th class="view-count">조회수</th>
                </tr>
                 <tr>
                 	<tr th:if="${dto != null}">
  					<td th:text="${dto.board_index}"></td>
					  <td th:text="${dto.theme}"></td>
					  <td th:text="${dto.person}"></td>
					  <td th:text="${dto.enterdate}"></td>
					  <td th:text="${dto.count}"></td>
					</tr>              
                 <tr>
                 	<th colspan="5" >내용</th>
                 </tr>
                 <tr>
                 	<td class="contents" colspan="5" th:text="${dto.content}" th:if="${dto != null}"></td>             	
                 </tr>
            </table>
            <div class="action-buttons">
            <a th:if="${session.user != null and session.user.userEmail == dto.person}" th:href="@{boardUpdatePage?board_index={boardIndex}(boardIndex=${dto.board_index})}">수정</a>
			<a th:if="${session.user != null and session.user.userEmail == dto.person}" th:href="@{boardDelete?board_index={boardIndex}(boardIndex=${dto.board_index})}">삭제</a>			            
                <a href="/boardList">목록으로</a>
            </div>
            <th:block th:replace="Util/side_bar :: side_bar"></th:block>
            <th:block th:replace="Util/footer :: footer"></th:block>
        </main>
    </div>
</body>
</html>
```html
<body>
    <div class="board_insert_body">
	    <!-- Header, Side bar, Footer를 Thymeleaf로 포함 -->
	    <th:block th:replace="Util/header :: header"></th:block>
        <main>
            <h2>글 등록</h2>
            <!-- 글 등록 폼 -->
            <form th:action="@{/board_insert}" method="post" name="board_insert_form">
            	<input type="hidden" th:value="${session.user.userEmail}" name="person">
                <table>
                    <tr>
                        <th>제목</th>
                        <!-- 제목 입력 필드 -->
                        <td><input type="text" name="theme" th:value="${theme}"></td>
                    </tr>
                    <tr>
                        <th>내용</th>
                        <!-- 내용 입력 필드 -->
                        <td><textarea name="content" class="board_insert_text" cols="100" rows="30" th:value="${content}"></textarea></td>
                    </tr>
                </table>
    			<button type="submit">등록</button>
				<button type="button" th:onclick="|javascript:history.back()|">취소</button>
				</form>
	
        </main>
    </div>

    <!-- Side bar, Footer를 Thymeleaf로 포함 -->
    <th:block th:replace="Util/side_bar :: side_bar"></th:block>
    <th:block th:replace="Util/footer :: footer"></th:block>
</body>
</html>
```html
<head>
<body>
    <div class="board_list_body">
	<th:block th:replace="Util/header :: header"></th:block>
        <main class="board_list_main">
        	<div class="board_list_menu">
            	<h1>게시판</h1>
	            	<a th:if="${session.user != null}" th:href="@{/boardinsertpage}">글쓰기</a>
    				        
            </div>
            <table class="board_list_table">
                <tr>
                    <th>번호</th>
                    <th>제목</th>
                    <th>작성자</th>
                    <th>작성일</th>
                </tr>
                <tr th:each="i : ${board_list}">
				    <td><a class="detail_link" th:href="@{/boardDetail(board_index=${i.board_index})}" th:text="${i.board_index}"></a></td>
				    <td><a class="detail_link" th:href="@{/boardDetail(board_index=${i.board_index})}" th:text="${i.theme}"></a></td>
				    <td><a class="detail_link" th:href="@{/boardListPerson(person=${i.person})}" th:text="${i.person}"></a></td>
				    <td><a th:text="${i.enterdate}"></a></td>				    
				</tr>

            </table>
            <th:block th:replace="Util/side_bar :: side_bar"></th:block>
            <th:block th:replace="Util/footer :: footer"></th:block>
        </main>
    </div>
</body>
</html>
```html
</head>
<body>
 <th:block th:replace="Util/header :: header"></th:block>
    <div class="my_board_body">
        <main class="board_list_main">
        	<div class="board_list_menu">
            	<h1>내가 쓴 글</h1>
            </div>
            <table class="board_list_table">
                <tr>
                    <th>번호</th>
                    <th>제목</th>
                    <th>작성자</th>
                    <th>작성일</th>                    
                </tr>
			    <tr th:each="i : ${my_board_list}">
			    <td><a th:href="@{/boardDetail(board_index=${i.board_index})}" th:text="${i.board_index}"></a></td>
			    <td>
			        <a th:href="@{/boardDetail(board_index=${i.board_index})}" th:text="${i.theme}"></a>
			    </td>
			    <td>
			        <a th:href="@{/boardDetail(board_index=${i.board_index})}" th:text="${i.person}"></a>
			    </td>
			    <td>
			        <a th:href="@{/boardDetail(board_index=${i.board_index})}" th:text="${i.enterdate}"></a>
			    </td>			    
			</tr>
               
            </table>     
            <th:block th:replace="Util/side_bar :: side_bar"></th:block>
            <th:block th:replace="Util/footer :: footer"></th:block>
        </main>
    </div>
</body>
</html>
```html
<body>
    <div class="board_update_body">
		<th:block th:replace="Util/header :: header"></th:block>
        <main>
        	<form th:action="@{/boardUpdate}" method="post" name="board_update_table" class="board_update_form">
        		<table>
        			<tr class="none_change_input">
	                    <th>번호</th>
	                    <th>작성자</th>
	                    <th>작성일</th>	                    
        			</tr>
        			<tr class="none_change_input">
					    <tr th:if="${dto != null}">
					    <td>
					        <input type="hidden" th:value="${dto.board_index}" name="board_index">
					        <div th:text="${dto.board_index}"></div>
					    </td>
					    <td>
					        <input type="hidden" th:value="${dto.person}" name="person">
					        <div th:text="${dto.person}"></div>
					    </td>
					    <td>
					        <input type="hidden" th:value="${dto.enterdate}" name="enterdate">
					        <div th:text="${dto.enterdate}"></div>
					    </td>					   
					</tr>
    
        			
        		</table>
        		<table>
        			<tr>
        				<th>제목</th>
   						<td><input th:value="${dto.theme}" name="theme" size=70></td>
        			</tr>
        			<tr>
        				<th>내용</th>
        				<td><textarea name="content" cols="100" rows="30" th:text="${dto.content}"></textarea></td>
        			</tr>
        			<tr>
        				<td colspan=5 class="board_update_button">
        					<input type="submit" value="수정">
        					<input type="button" value="취소" onClick="history.back()">
        				</td>
        			</tr>
        		</table>
        	</form>
            <th:block th:replace="Util/side_bar :: side_bar"></th:block>
            <th:block th:replace="Util/footer :: footer"></th:block>
        </main>
    </div>
</body>
</html>
```html
<head>
    <meta charset="UTF-8">
    <title></title>
</head>
<body>
    <div th:if="${row == 1}">
        <script>
            alert("수정 완료");
            window.location = `/boardList`; 
        </script>
    </div>

    <!-- 회원가입 실패 메시지 -->
    <div th:if="${row == 0}">
        <script>
            alert("등록 실패");
            history.back();
        </script>
    </div>
</body>
</html>
```html
<%
   int row = (int)request.getAttribute("row");
   
   if(row==1){
%>
   <script>
      alert("삭제완료");
      location.href="/boardList";
   </script>
<%
   }else{
%>   
   <script>
      alert("실패");
      history.back();
   </script>
<%
   }
%>