# 📌 카테고리 별 pc 리스트
 - header, main, footer 로 구성 (header 와 footer 는 util 폴더에 따로 작성 후 th:replace 로 삽입)
 - 테이블의 category 값을 parameter로 전달받아 category 값에 맞는 섹션(이미지, pc 리스트) 표시

   (jsp 프로젝트에서는 하나의 페이지로 작성했지만, thymeleaf 프로젝트에서는 javascript 에서 category 값을 받는 표현식에서 문제가 생겨 임시로 category 별로 페이지 작성 (추후 수정))
 - 추천 Pc 리스트 표시

### 💻 code
<details>
<summary>PC 상세 페이지 (Pc/etcPC_home.html)</summary>

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>와나다 조립 PC</title>
<link rel="stylesheet" href="/Css/util.css" />
<script type="text/javascript" src="/Script/script"></script>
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
<summary>parameter (category) 전달</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/category.png)

</details>

<details>
<summary>카테고리 별 pc (가정용)</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/etcPC_home.png)
![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/etcPC_home_2.png)

</details>

<details>
<summary>카테고리 별 pc (사무용)</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/etcPC_office.png)
![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/etcPC_office_2.png)

</details>

<details>
<summary>추천 pc 리스트</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/index/pc_detail_pc_list.png)

</details>