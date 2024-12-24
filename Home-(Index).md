# 📌 Index
 - header, main, footer 로 구성 (header 와 footer 는 util 폴더에 따로 작성 후 th:replace 로 삽입)
 - 비 로그인 시 로그인, 회원가입 / 로그인 시 아이디, 로그아웃, 마이 페이지 표시
 - DB의 category 에 맞는 Pc 상세 페이지로 연결되는 이미지 슬라이드 (5초 후 넘김)
 - 이미지와 동일한 category 의 Pc 리스트를 성능별로 4개까지 표시
 - 커뮤니티의 최신 글 8개까지 표시

### 💻 code
<details>
<summary>Header (Util/header.html)</summary>

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>header</title>
    <script type="text/javascript" src="/Script/script"></script>
</head>
<body>
    <div class="header_body" th:fragment="header">
        <div class="header_all">
            <th:block th:replace="Util/main_logo :: main_logo"></th:block>
            <div class="header_search_bar">
                <form name="search_bar" action="/search" method="get">
                    <div class="search_container">
                        <input name="text" placeholder="검색어를 입력하세요.">
                        <button type="button" th:onclick="search_button()">
                            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-search" viewBox="0 0 16 16">
                                <path d="M11.742 10.344a6.5 6.5 0 1 0-1.397 1.398h-.001q.044.06.098.115l3.85 3.85a1 1 0 0 0 1.415-1.414l-3.85-3.85a1 1 0 0 0-.115-.1zM12 6.5a5.5 5.5 0 1 1-11 0 5.5 5.5 0 0 1 11 0"/>
                            </svg>
                        </button>
                    </div>
                </form>
            </div>
            <div class="header_link">
            	<div th:if="${session.user != null}">
            		<span class="userInfo" th:text="${session.user.userName + ' 님'}"></span>
            	</div>
                <div th:if="${session.user == null}">
                    <a th:href="@{/userLoginPage}">로그인</a>
                    <a th:href="@{/userInsertPage}">회원가입</a>
                </div>
                <div th:if="${session.user != null}">
                    <a th:href="@{/user_logout}">로그아웃</a>
                    <a th:href="@{/userMyPage}">마이 페이지</a>
                </div>
            </div>
        </div>
        <div>
            <ul class="header_navigation">
                <li><a th:href="@{/etcPC(category='home')}">조립 PC</a></li>
                <li><a th:href="@{/Product/Product_main}">PC 부품</a></li>
                <li><a th:href="@{/Product/Product_CPU}">CPU</a></li>
                <li><a th:href="@{/Product/Product_MB}">메인보드</a></li>
                <li><a th:href="@{/Product/Product_GPU}">그래픽카드</a></li>
                <li><a th:href="@{/Product/Product_RAM}">램</a></li>
                <li><a th:href="@{/Product/Product_SSD}">SSD</a></li>
                <li><a th:href="@{/Product/Product_COOLER}">쿨러/튜닝</a></li>
                <li><a th:href="@{/Product/Product_HDD}">HDD</a></li>
                <li><a th:href="@{/Product/Product_CASE}">케이스</a></li>
                <li><a th:href="@{/Product/Product_POWER}">파워</a></li>
                <li><a th:href="@{/boardList}">커뮤니티</a></li>
            </ul>
        </div>
    </div>
</body>
</html>
```

</details>

<details>
<summary>header, footer 삽입 (index.html)</summary>

```html
<th:block th:replace="Util/header :: header"></th:block>
<th:block th:replace="Util/side_bar :: side_bar"></th:block>
<th:block th:replace="Util/footer :: footer"></th:block>
```

</details>

<details>
<summary>이미지 슬라이드 (index.html)</summary>

```html
<section class="main_banner">
    <div class="banner_images">
	<th:block th:each="i, status : ${indexBannerList}">
	    <div class="banner_item" th:style="${status.index == 0 ? 'display: block' : 'display: none'}">
		<a th:href="@{${i.page_link}(category=${i.category})}">
		    <img th:src="@{'/Image/' + ${i.index_image}}" />
		</a>
                <div class="image-counter" th:text="${status.index + 1} + ' / ' + ${#lists.size(indexBannerList)}"></div>
	    </div>
	</th:block>
    </div>
    <div class="arrow left" onclick="prevImage()">&#10094;</div>
    <div class="arrow right" onclick="nextImage()">&#10095;</div>
</section>
<script>
    let currentIndex = 0;
    const items = document.querySelectorAll('.banner_item');
    
    function showImage(index) {
        items.forEach((item, i) => {
            item.style.display = (i === index) ? 'block' : 'none';
        });
    }

    function nextImage() {
        currentIndex = (currentIndex + 1) % items.length;
        showImage(currentIndex);
    }

    function prevImage() {
        currentIndex = (currentIndex - 1 + items.length) % items.length;
        showImage(currentIndex);
    }

    setInterval(nextImage, 3000);
</script>
```

</details>

<details>
<summary>UserController.java</summary>

```java
	// ** 회원가입
	
	@PostMapping("join")
	public ResponseEntity<String> join(@RequestBody User request) {
		
		request.setPassword(passwordEncoder.encode(request.getPassword()));
		
		if (!request.getAddress_zip().equals("") && !request.getAddress().equals("") && !request.getAddress_detail().equals("")) {
			Delivery_address delivery = new Delivery_address();
			delivery.setUser_id(request.getId());
			delivery.setName(request.getName());
			delivery.setAddress_zip(request.getAddress_zip());
			delivery.setAddress(request.getAddress());
			delivery.setAddress_detail(request.getAddress_detail());
			delivery.setAddress_as("기본 배송지");
			delivery.setBasic_address(true);
			delivery.setPhone_number(request.getPhone_number());
			
			dservice.register(delivery);
		}
		
		if (service.selectOne(request.getId()) == null) {
			service.register(request);
			return new ResponseEntity<>("회원가입 완료", HttpStatus.OK);
		} else {
			return new ResponseEntity<>("이미 존재하는 아이디입니다.", HttpStatus.UNAUTHORIZED);
		}
	}
	
	// ** 아이디 중복 체크
	@PostMapping("/idDupCheck")
	public ResponseEntity<String> idDupCheck(@RequestBody User request) {
		User check = service.selectOne(request.getId());
		
		if (check != null) {
			return new ResponseEntity<> ("중복 아이디입니다.", HttpStatus.BAD_GATEWAY);
		} else {
			return new ResponseEntity<> ("사용 가능한 아이디입니다.", HttpStatus.OK);
		}
	}
```

</details>

### 📷 Views
<details>
<summary>필수 입력 섹션</summary>

![필수 입력](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_basic_part.png)

</details>

<details>
<summary>부가 정보 및 약관 동의 섹션</summary>

![부가 정보 및 약관 동의](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_select_part.png)

</details>

<details>
<summary>유효성 검사</summary>

![유효성 검사](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_basic_part_valid_check.png)

</details>

<details>
<summary>유효성 검사 통과</summary>

![유효성 검사 통과](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_basic_part_valid_check_complete.png)

</details>

<details>
<summary>주소 검색</summary>

![주소 검색](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_select_part_search_address.png)

</details>

<details>
<summary>주소 다음에 입력 체크박스 선택 시</summary>

![다음에 입력](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_select_part_check_search_address.png)

</details>

<details>
<summary>이용 약관</summary>

![이용약관](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_modal.png)

</details>

<details>
<summary>필수 이용 약관 미동의 시</summary>

![필수 미동의](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_modal_check.png)

</details>

<details>
<summary>약관 전체 동의 체크 시</summary>

![전체 동의](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_check_all.png)

</details>

<details>
<summary>필수 동의 약관 체크 해제 시</summary>

![필수 동의 해제](https://github.com/redswer/finalProject/blob/main/views/user/JoinMembership_not_check.png)

</details>