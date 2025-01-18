# 📌 カテゴリー別PCリスト
 - indexページのイメージ　スライドやPCメニューをクリックして移動
 - DBのテーブルのcategoryをparameterで伝達してもらってcategoryに合うsection（イメージとPCのリスト）を表示

（jspのプロジェクトでは一つのページで作りましたが、thymeleafのプロジェクトではjavascriptでcategoryを使う時の表現式に問題があって一時的にcategory別にページを作成しました。）

 - おすすめのPCリスト表示

### 💻 code
<details>
<summary>PC詳細ページ（Pc/etcPC_home.html）</summary>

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
<summary>カテゴリー別PC（etcPc／gamePc）（IndexController.java）</summary>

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
<summary>parameter（category）伝達</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/category.png)

</details>

<details>
<summary>カテゴリー別PC（etcPcの下位のカテゴリーとgamePc）</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/etcPC_home.png)
![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/etcPC_home_2.png)

</details>

<details>
<summary>ゲイムPC選択時</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/pc/gamePC.png)

</details>

<details>
<summary>おすすめのPCリスト</summary>

![필수 입력](https://github.com/redswer/ProjectWanadaPc-SpringBootThymeleaf/blob/main/views/index/pc_detail_pc_list.png)

</details>