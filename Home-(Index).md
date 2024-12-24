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
<summary>이미지 슬라이드</summary>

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
<summary>Pc 리스트</summary>

```html
<th:block th:each="i : ${indexGamePcList}">
    <div class="game_pc_contents">
	<a th:href="@{/gamePC(category=${i.category})}" class="index_pc_image">
	    <img th:src="@{/Image/{image}(image=${i.image})}" />
	    <span class="index_game_pc_main_txt" th:text="${i.subject}"></span>
	    <span class="index_game_pc_sub_txt" th:text="${i.information}"></span>
	</a>
    </div>
</th:block>
```

</details>

<details>
<summary>IndexController.java</summary>

```java
package com.wanada.controller;

import java.util.ArrayList;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;

import com.wanada.dto.BoardDTO;
import com.wanada.dto.CaseDTO;
import com.wanada.dto.CoolerDTO;
import com.wanada.dto.CpuDTO;
import com.wanada.dto.GpuDTO;
import com.wanada.dto.HddDTO;
import com.wanada.dto.IndexBannerDTO;
import com.wanada.dto.IndexGamePcDTO;
import com.wanada.dto.MainBoardDTO;
import com.wanada.dto.PcDTO;
import com.wanada.dto.PowerDTO;
import com.wanada.dto.RamDTO;
import com.wanada.dto.RecommandPcDTO;
import com.wanada.dto.SsdDTO;
import com.wanada.service.IndexService;

import jakarta.servlet.http.HttpServletRequest;


@Controller
public class IndexController {
	@Autowired
	private IndexService service;
	
	@RequestMapping({"/", "/index"})
	public String index(Model model) {
		List<IndexBannerDTO> list = service.indexBannerList();
		List<IndexGamePcDTO> list2 = service.indexGamePcList();
		List<RecommandPcDTO> list3 = service.recommandPcGameList();
		List<RecommandPcDTO> list4 = service.recommandPcPartsList();
		
		List<PcDTO> intelPcList = new ArrayList<>();
		List<PcDTO> rtxPcList = new ArrayList<>();
		List<PcDTO> ryzenPcList = new ArrayList<>();
		List<PcDTO> battleGroundPcList = new ArrayList<>();
		List<PcDTO> LeagueOfLegendPcList = new ArrayList<>();
		
		for (int i = 0; i < list4.size(); i++) {
			String category = list4.get(i).getCategory();
			
			switch (category) {
				case "intel":
					intelPcList = service.indexPcList(category);
//					for (int j = 0; j < intelPcList.size(); j++) {
//						String[] a = intelPcList.get(j).getProduct_name().split("/");
//						intelPcList.get(j).setProduct_name(a[0]);
//					}
					break;
				case "rtx":
					rtxPcList = service.indexPcList(category);
					break;
				case "ryzen":
					ryzenPcList = service.indexPcList(category);
					break;
			}
		}
		
		for (int i = 0; i < list3.size(); i++) {
			String category = list3.get(i).getCategory();
			
			switch (category) {
				case "battleGround":
					battleGroundPcList = service.indexPcList(category);
					break;
				case "leagueOfLegend":
					LeagueOfLegendPcList = service.indexPcList(category);
					break;
			}
		}
		
		List<BoardDTO> blist = service.indexBoardList();
		
		for (int i = 0; i < blist.size(); i++) {
			if (blist.get(i).getTheme().length() >= 10) {
				blist.get(i).setTheme(blist.get(i).getTheme().substring(0, 10) + "...");
			}
			
			if (blist.get(i).getContent().length() >= 25) {
				blist.get(i).setContent(blist.get(i).getContent().substring(0, 25) + "...");
			}
		}
		
		List<BoardDTO> list5 = blist.subList(0, 4);
		List<BoardDTO> list6 = blist.subList(4, 8);
		
		
		model.addAttribute("indexBannerList", list);
		model.addAttribute("indexGamePcList", list2);
		model.addAttribute("recommandPcGameList", list3);
		model.addAttribute("recommandPcPartsList", list4);
		model.addAttribute("indexBoardList_1", list5);
		model.addAttribute("indexBoardList_2", list6);
		model.addAttribute("intelPcList", intelPcList);
		model.addAttribute("rtxPcList", rtxPcList);
		model.addAttribute("ryzenPcList", ryzenPcList);
		model.addAttribute("battleGroundPcList", battleGroundPcList);
		model.addAttribute("leagueOfLegendPcList", LeagueOfLegendPcList);
		
		return "index";
	}
	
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
	
	@RequestMapping("pcDetail")
	public String pcDetail(HttpServletRequest request, Model model) {
		int product_id = Integer.parseInt(request.getParameter("product_id"));
		
		PcDTO dto = service.pcDetail(product_id);
		
		CpuDTO cpu = service.cpu(product_id);
		String[] core = cpu.getCPU_CORE().split("_");
		cpu.setCPU_CORE(core[0]);
		String[] thread = cpu.getCPU_THREAD().split("_");
		cpu.setCPU_THREAD(thread[0]);
		
		CoolerDTO cooler = service.cooler(product_id);
		MainBoardDTO mainboard = service.mainboard(product_id);
		RamDTO ram = service.ram(product_id);
		GpuDTO gpu = service.gpu(product_id);
		SsdDTO ssd = service.ssd(product_id);
		PowerDTO power = service.power(product_id);
		
		CaseDTO pc_case = service.pc_case(product_id);
		if (pc_case.getCOOLING_FAN().equals(".")) {
			pc_case.setCOOLING_FAN("없음");
		}
		
		model.addAttribute("dto", dto);
		model.addAttribute("cpu", cpu);
		model.addAttribute("cooler", cooler);
		model.addAttribute("mainboard", mainboard);
		model.addAttribute("ram", ram);
		model.addAttribute("gpu", gpu);
		model.addAttribute("ssd", ssd);
		model.addAttribute("power", power);
		model.addAttribute("case", pc_case);
		
		return "Pc/pc_detail";
	}
	
	@RequestMapping("/windowGuide")
	public String windowGuide() {
		return "Pc/windowGuide";
	}
	
	@RequestMapping("/windowInstall")
	public String windowInstall() {
		return "Pc/windowInstall";
	}
	
	@RequestMapping("/search")
	public String search(String text, Model model) {
		List<BoardDTO> list = service.searchBoard(text);
		List<CaseDTO> caseList = service.searchCase(text);
		List<CoolerDTO> coolerList = service.searchCooler(text);
		List<CpuDTO> cpuList = service.searchCpu(text);
		List<GpuDTO> gpuList = service.searchGpu(text);
		List<HddDTO> hddList = service.searchHdd(text);
		List<MainBoardDTO> mainboardList = service.searchMainBoard(text);
		List<PowerDTO> powerList = service.searchPower(text);
		List<RamDTO> ramList = service.searchRam(text);
		List<SsdDTO> ssdList = service.searchSsd(text);
		List<PcDTO> pcList = service.searchPc(text);
		
		for (int i = 0; i < list.size(); i++) {
			if (list.get(i).getTheme().length() >= 10) {
				list.get(i).setTheme(list.get(i).getTheme().substring(0, 10) + "...");
			}
			
			if (list.get(i).getContent().length() >= 40) {
				list.get(i).setContent(list.get(i).getContent().substring(0, 40) + "...");
			}
		}
		
		model.addAttribute("text", text);
		model.addAttribute("board", list);
		model.addAttribute("case", caseList);
		model.addAttribute("cooler", coolerList);
		model.addAttribute("cpu", cpuList);
		model.addAttribute("gpu", gpuList);
		model.addAttribute("hdd", hddList);
		model.addAttribute("mainboard", mainboardList);
		model.addAttribute("power", powerList);
		model.addAttribute("ram", ramList);
		model.addAttribute("ssd", ssdList);
		model.addAttribute("pc", pcList);
		
		return "Util/search_result";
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