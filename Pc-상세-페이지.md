# 📌 Pc 상세 페이지
 - header, main, footer 로 구성 (header 와 footer 는 util 폴더에 따로 작성 후 th:replace 로 삽입)
 - parameter 의 category 값에 맞는 섹션 표시

   (jsp 프로젝트에서는 하나의 페이지로 작성했지만, thymeleaf 프로젝트에서는 javascript 에서 category 값을 받는 표현식에서 문제가 생겨 임시로 category 별로 페이지 작성 (추후 수정))
 - category 에 맞는 Pc 리스트 표시

### 💻 code
<details>
<summary>PC 상세 페이지 (Util/etcPC_home.html)</summary>

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>와나다 조립 PC</title>
<link rel="stylesheet" href="/Css/util.css" />
<script type="text/javascript" src="/Script/script"></script>
<style type="text/css">
    .etcPC_body {
        width: 1260px;
        margin: 0 auto;
        margin-top: 10px;
    }

    .recommend_product_section {
        display: flex;
        flex-direction: column;
        gap: 20px;
    }

    .recommend_product_section div {
        display: flex;
        justify-content: flex-start;
        padding-bottom: 20px;
    }

	.recommend_product_section div:nth-child(even) {
	    display: flex;
	    flex-direction: row-reverse; /* 내용이 오른쪽에서 왼쪽으로 배열되도록 설정 */
	}
	
	.recommend_product_section div:not(:last-child) {
	    border-bottom: 1px solid silver;
	}

    .etcPC_main_contents {
        background-color: #f9ebeb;
        padding: 5px 15px;
    }

    .image-section {
        margin-top: 20px;
    }

    .image-section img {
        max-width: 100%;
        height: auto;
    }

    .pc-list {
        list-style-type: none;
        padding: 0;
        display: flex; /* flex로 변경 */
        justify-content: space-between; /* 항목 사이의 간격 조정 */
        border: 1px solid black;
        width: 80%; /* 원하는 너비 조정 */
        margin: 0 auto; /* 중앙 정렬 */
    }

    .pc-item {
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 10px 0; /* 위아래 패딩 추가 */
        cursor: pointer;
        transition: background-color 0.3s;
        flex-grow: 1; /* 동일한 너비로 확장 */
        text-align: center; /* 텍스트 중앙 정렬 */
        position: relative; /* 선을 위치시키기 위해 필요 */
    }

    .pc-item:not(:last-child)::after {
        content: '';
        position: absolute;
        right: 0;
        height: 100%; /* 선 높이 조정 */
        width: 1px; /* 선 두께 조정 */
        background-color: black; /* 선 색상 */
    }

    /* 마우스 오버 효과 */
    .pc-item:hover {
        background-color: rgba(255, 0, 0, 0.3); /* 원하는 색으로 변경 */
    }
    
    .pc-item a {
    	text-decoration: none;
    	color: black;
    }
    
        .index_pc_container_1 {
		display: flex;
		justify-content: space-around;
	}
	
	.index_pc_container_1 a {
		text-decoration: none;
		color: black;
		margin: 50px auto;
	}
	
	.index_pc_container_1 a:hover {
		transform: scale(1.05);
		text-decoration: underline;
	}
	
	.index_pc_a_1 {
		display: flex;
		flex-flow: column;
		margin-bottom: 20px;
		justify-content: flex-end;
	}
	
	.index_pc_image_1 {
		width: 200px;
		margin-bottom: 10px;
	}
	
	.index_pc_name_1 {
		text-align: center;
		color: blue;
	}
	
	.index_pc_container {
	width: calc(100% - 440px);
	display: flex;
	}
	
	.index_pc_container a {
		text-decoration: none;
		color: black;
	}
	
	.index_pc_container a:hover {
		transform: scale(1.05);
		text-decoration: underline;
	}
	
	.index_pc_a {
		display: flex;
		flex-flow: column;
		margin-bottom: 20px;
		justify-content: flex-end;
		margin: 10px calc((790px - (150px * 4)) / 8);
	}
	
	.index_pc_image {
		width: 150px;
		height: 160px;
		margin-bottom: 10px;
	}
	
	.index_pc_name {
		text-align: center;
		color: blue;
	}
</style>
</head>
<body>
    <div class="etcPC_body">
        <header>
            <th:block th:replace="Util/header :: header"></th:block>
            <th:block th:replace="Util/side_bar :: side_bar"></th:block>
        </header>
        <main>
            <div class="ad">
                <a href="/etcPC?category=ryzen">
                    <img alt="main_ad" src="/Image/ad_index_1.jpg">
                </a>
            </div>
            <div class="etcPC_main_contents">
	            <h2 th:text="${dto.subject}"></h2>
                <div class="pc_list_container">
                    <ul class="pc-list">
						<li th:each="i : ${index_banner_list}" class="pc-item">
							<a th:href="@{${i.page_link}(category=${i.category})}" th:text="${i.subject}"></a>
						</li>
						<li class="pc-item"><a href="gamePC?category=leagueOfLegend">게임용 PC</a></li>
                    </ul>
                </div>
                <div th:object="${dto}" class="image-section">
	                <img th:src="@{'/Image/' + ${dto.page_image}}">
	                <div class="index_pc_container_1">
	                	<th:block th:each="i : ${homePcList}">
             				<a th:href="@{/pcDetail(product_id=${i.product_id})}" class="index_pc_a_1">
             					<img th:src="@{/Image/Product/{image}(image=${i.image})}" class="index_pc_image_1">
             					<span class="index_pc_name_1">가정용 조립PC</span>
             					<span th:text="${i.product_name}"></span>
             				</a>
             			</th:block>
	                </div>
                </div>
                <div class="recommend_product_section">
                    <th:block th:each="i : ${recommand_pc_parts_list}">
                        <div>
                            <a th:href="@{etcPC(category=${i.category})}">
                                <img th:src="@{'/Image/' + ${i.image}}">
                            </a>
                            <div th:if="${i.category == 'intel'}" class="index_pc_container">
	                			<th:block th:each="j : ${intelPcList}">
	                				<a th:href="@{/pcDetail(product_id=${j.product_id})}" class="index_pc_a">
	                					<img th:src="@{/Image/Product/{image}(image=${j.image})}" class="index_pc_image">
	                					<span class="index_pc_name">INTEL 조립PC</span>
	                					<span th:text="${j.product_name}"></span>
	                				</a>
	                			</th:block>
	                		</div>
	                		<div th:if="${i.category == 'rtx'}" class="index_pc_container">
	                			<th:block th:each="j : ${rtxPcList}">
	                				<a th:href="@{/pcDetail(product_id=${j.product_id})}" class="index_pc_a">
	                					<img th:src="@{/Image/Product/{image}(image=${j.image})}" class="index_pc_image">
	                					<span class="index_pc_name">NVIDIA 조립PC</span>
	                					<span th:text="${j.product_name}"></span>
	                				</a>
	                			</th:block>
	                		</div>
	                		<div th:if="${i.category == 'ryzen'}" class="index_pc_container">
	                			<th:block th:each="j : ${ryzenPcList}">
	                				<a th:href="@{/pcDetail(product_id=${j.product_id})}" class="index_pc_a">
	                					<img th:src="@{/Image/Product/{image}(image=${j.image})}" class="index_pc_image">
	                					<span class="index_pc_name">AMD 조립PC</span>
	                					<span th:text="${j.product_name}"></span>
	                				</a>
	                			</th:block>
	                		</div>
                        </div>
                    </th:block>
                </div>
            </div>
        </main>
        <footer>
            <th:block th:replace="Util/footer :: footer"></th:block>
        </footer>
    </div>
</body>
</html>
```

</details>

<details>
<summary>etcPc / gamePc (IndexController.java)</summary>

```java
	@RequestMapping("/etcPC")
	public String etcPC(HttpServletRequest request, Model model) {
		String category = request.getParameter("category");
		String url = "Pc/etcPC_1";
		IndexBannerDTO dto = service.etcPC(category);
		List<IndexBannerDTO> list = service.indexBannerList();
		List<RecommandPcDTO> list2 = service.recommandPcPartsList();
		
		List<PcDTO> rtxPcList = service.indexPcList("rtx");
		List<PcDTO> intelPcList = service.indexPcList("intel");
		List<PcDTO> ryzenPcList = service.indexPcList("ryzen");
		List<PcDTO> homePcList = new ArrayList<>();
		List<PcDTO> officePcList = new ArrayList<>();
		List<PcDTO> editPcList = new ArrayList<>();
		
		if(category.equals("home")) {
			homePcList = service.indexPcList(category);
			url = "Pc/etcPC_home";
		} else if (category.equals("office")) {
			officePcList = service.indexPcList(category);
			url = "Pc/etcPC_office";
		} else if (category.equals("ryzen")) {
			url = "Pc/etcPC_2";
		} else if (category.equals("intel")) {
			url = "Pc/etcPC_3";
		} else if (category.equals("edit")) {
			editPcList = service.indexPcList(category);
			url = "Pc/etcPC_edit";
		}
		
		model.addAttribute("index_banner_list", list);
		model.addAttribute("dto", dto);
		model.addAttribute("index_category", category);
		model.addAttribute("recommand_pc_parts_list", list2);
		model.addAttribute("intelPcList", intelPcList);
		model.addAttribute("rtxPcList", rtxPcList);
		model.addAttribute("ryzenPcList", ryzenPcList);
		model.addAttribute("homePcList", homePcList);
		model.addAttribute("officePcList", officePcList);
		model.addAttribute("editPcList", editPcList);
		
		return url;
	}
	
	@RequestMapping("/gamePC")
	public String gamePC(HttpServletRequest request, Model model) {
		String category = request.getParameter("category");
		String url = "Pc/gamePC_4";
		IndexGamePcDTO dto = service.gamePC(category);
		List<IndexGamePcDTO> list = service.indexGamePcList();
		List<RecommandPcDTO> list2 = service.recommandPcGameList();
		
		List<PcDTO> battleGroundPcList = service.indexPcList("battleGround");
		List<PcDTO> leagueOfLegendPcList = service.indexPcList("leagueOfLegend");
		List<PcDTO> blackMythPcList = new ArrayList<>();
		List<PcDTO> godOfWarPcList = new ArrayList<>();
		
		List<PcDTO> rtxPcList = service.indexPcList("rtx");
		List<PcDTO> intelPcList = service.indexPcList("intel");
		List<PcDTO> ryzenPcList = service.indexPcList("ryzen");
		
		if(category.equals("leagueOfLegend")) {
			leagueOfLegendPcList = service.indexPcList(category);
			url = "Pc/gamePC_4";
		} else if (category.equals("battleGround")) {
			battleGroundPcList = service.indexPcList(category);
			url = "Pc/gamePC_1";
		} else if (category.equals("blackMyth")) {
			blackMythPcList = service.indexPcList(category);
			url = "Pc/gamePC_3";
		} else if (category.equals("godOfWar")) {
			godOfWarPcList = service.indexPcList(category);
			url = "Pc/gamePC_2";
		}
		
		model.addAttribute("index_game_pc_list", list);
		model.addAttribute("dto", dto);
		model.addAttribute("category", category);
		model.addAttribute("recommand_pc_game_list", list2);
		model.addAttribute("leagueOfLegend", leagueOfLegendPcList);
		model.addAttribute("battleGround", battleGroundPcList);
		model.addAttribute("blackMyth", blackMythPcList);
		model.addAttribute("godOfWar", godOfWarPcList);
		model.addAttribute("intelPcList", intelPcList);
		model.addAttribute("rtxPcList", rtxPcList);
		model.addAttribute("ryzenPcList", ryzenPcList);
		
		return url;
	}
```

</details>

### 📷 Views

<details>
<summary>추천 pc 리스트</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/index/pc_detail_pc_list.png)

</details>

섹션 별 이미지 추가