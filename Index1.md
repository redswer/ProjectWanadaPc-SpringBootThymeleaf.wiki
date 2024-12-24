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
<summary>유효성 검사 (JoinMembership.jsx)</summary>

```javascript
    const [emailName, setEmailName] = useState('');
    const [emailDomain, setEmailDomain] = useState('');
    const [password, setPassword] = useState('');
    const [passwordCheck, setPasswordCheck] = useState('');
    const [name, setName] = useState('');
    const [phone_number, setPhone_number] = useState('');

    const [emailError, setEmailError] = useState('');
    const [passwordError, setPasswordError] = useState('');
    const [passwordCheckError, setPasswordCheckError] = useState('');
    const [nameError, setNameError] = useState('');
    const [phone_numberError, setPhone_numberError] = useState('');

    const [emailValid, setEmailValid] = useState(false);
    const [passwordValid, setPasswordValid] = useState(false);
    const [passwordCheckValid, setPasswordCheckValid] = useState(false);
    const [phone_numberValid, setPhone_numberValid] = useState(false);
    const [nameValid, setNameValid] = useState(false);

    const passwordRegex = /[!@#$%^&*(),.?":{}|<>]/;
    const nameRegex = /^[가-힣a-zA-Z]*$/;
    const phoneNumberRegex = /^010\d{7,8}$/;

    const handleEmailDomainChange = (event) => {
        const selectedDomain = event.target.value;
        setEmailDomain(selectedDomain);

        // "직접입력"이 아닌 경우에만 값을 설정
        if (selectedDomain === '직접입력') {
            setEmailDomain('');
        } else {
            setEmailDomain(selectedDomain);
        }
    };

    const validateEmail = () => {
        setEmailValid(false);
        if (!emailDomain.includes('.') || emailName === '') {
            setEmailError('유효한 이메일 형식이 아닙니다.');
        } else {
            setEmailError('아이디 중복을 체크해주세요');
        }
    }
    const validatePassword = () => {
        if (password.length < 7 || password.length > 15) {
            setPasswordError('비밀번호는 7자 이상, 15자 이하여야 합니다.');
            setPasswordValid(false);
        } else if (!passwordRegex.test(password)) {
            setPasswordError('비밀번호에는 특수문자가 하나 이상 포함되어야 합니다.');
            setPasswordValid(false);
        } else {
            setPasswordError('');
            setPasswordValid(true);
        }
    }
    const validatePasswordCheck = () => {
        if (password !== passwordCheck) {
            setPasswordCheckError('비밀번호가 일치하지 않습니다.');
            setPasswordCheckValid(false);
        } else {
            setPasswordCheckError('');
            setPasswordCheckValid(true);
        }
    }
    const validateName = () => {
        if (name.length < 2 || !nameRegex.test(name)) {
            setNameError('유효한 이름이 아닙니다.');
            setNameValid(false);
        } else {
            setNameError('');
            setNameValid(true);
        }
    }
    const validatePhone_number = () => {
        if (!phoneNumberRegex.test(phone_number)) {
            setPhone_numberError('유효한 전화번호 형식이 아닙니다.');
            setPhone_numberValid(false);
        } else {
            setPhone_numberError('');
            setPhone_numberValid(true);
        }
    }
```

</details>

<details>
<summary>주소 검색 (카카오 주소검색 api 활용)(SearchAddress.jsx)</summary>

```javascript
import * as React from 'react-daum-postcode';
import DaumPostcode from 'react-daum-postcode';
import './SearchAddress.css';
import { useState } from 'react';

function SearchAddress({ onAddress_zip, onAddress, onAddress_detail }) {
    const [address_zip, setAddress_zip] = useState('');
    const [address, setAddress] = useState('');
    const [address_detail, setAddress_detail] = useState('');
    const [showAddressSearch, setShowAddressSearch] = useState(false);

    const handleComplete = (data) => {
        let selectedAddress = data.userSelectedType === 'R' ? data.roadAddress : data.jibunAddress;

        if (data.userSelectedType === 'R') {
            let detailAddr = '';

            if (data.bname !== '' && /[동|로|가]$/g.test(data.bname)) {
                detailAddr += data.bname;
            }
            if (data.buildingName !== '' && data.apartment === 'Y') {
                detailAddr += detailAddr !== '' ? `, ${data.buildingName}` : data.buildingName;
            }
            if (detailAddr !== '') {
                detailAddr = ` (${detailAddr})`;
            }

            setAddress_detail(detailAddr);
        } else {
            setAddress_detail('');
        }

        setAddress_zip(data.zonecode);
        setAddress(selectedAddress);
        document.getElementById('sample6_postcode').value = data.zonecode;
        document.getElementById('sample6_address').value = selectedAddress;
        setShowAddressSearch(false);

        onAddress_zip(data.zonecode);
        onAddress(selectedAddress);
    };

    const resetAddress = () => {
        setAddress_zip('');
        setAddress('');
        setAddress_detail('');
    };

    return (
        <div className='SearchAddress'>
            <div className='search_address_btn_container'>
                <button type="button" onClick={() => setShowAddressSearch(true)} className='SearchAddress_btn'>
                    주소 검색
                </button>
                <button type="button" onClick={resetAddress} className='SearchAddress_btn'>
                    주소 초기화
                </button>
            </div>
            {showAddressSearch && (
                <div className='DaumPostcode'>
                    <DaumPostcode onComplete={handleComplete}></DaumPostcode>
                </div>
            )}
            <div>
                <input
                    type="text"
                    id="sample6_postcode"
                    name='address_zip'
                    placeholder="우편번호"
                    value={address_zip}
                    onChange={(e) => onAddress_zip(e.target.value)}
                    readOnly
                />
                <br />
                <input
                    type="text"
                    id="sample6_address"
                    name='address'
                    placeholder="주소"
                    value={address}
                    onChange={(e) => onAddress(e.target.value)}
                    readOnly
                />
                <br />
                <input
                    type="text"
                    id="sample6_detailAddress"
                    name='address_detail'
                    placeholder="상세주소"
                    autoComplete='off'
                    value={address_detail}
                    onChange={(e) => {
                        setAddress_detail(e.target.value);
                        onAddress_detail(e.target.value);
                    }}
                />
            </div>
        </div>
    );
}

export default SearchAddress;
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