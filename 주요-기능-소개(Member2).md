# 📌 Member
## ✔️ MyPage(작성글)
* 로그인을 했을 때 사용이 가능하고, 로그인시 생성되는 Session의 회원 번호와 게시글의 회원 번호와 비교하여 내가 작성한 게시글 리스트를 뽑아온다.
* Ajax를 이용한 게시글 좋아요, 좋아요 취소 처리
* 리스트에 보이는 좋아요, 댓글 수 노출
* criteria를 이용한 페이징 처리
## 💻 code
<details>
  <summary>MyPageController.java</summary>
  <div markdown="">

````java
@Controller
@RequestMapping("/user/*")
@RequiredArgsConstructor
public class MyPageController {

private final MyPageService myPageService;

    @GetMapping("/myboard")
    public String myboard(HttpServletRequest req, Model model, Criteria03 criteria03){
        Long userNum = (Long)req.getSession().getAttribute("userNumber");
        List<BoardVo> boardList = myPageService.myBoard(userNum != null ? userNum : 0, criteria03);

        model.addAttribute("myList", myPageService.myBoard(userNum, criteria03));
        model.addAttribute("boardList",boardList);
        model.addAttribute("pageInfo",new Page03Vo(criteria03, myPageService.getTotal(userNum)));


        return "user/myboard";
    }

}
````

</div>
</details>

<details>
  <summary>MyPageService.java</summary>
  <div markdown="">

````java
@Service
@RequiredArgsConstructor
@Transactional
public class MyPageService {

    private final MyPageMapper myPageMapper;

//    작성글 조회
    public List<BoardVo> myBoard(Long userNumber, Criteria03 criteria03){
        if(userNumber == null){
            throw new IllegalArgumentException("회원번호 누락");
        }

    return Optional.ofNullable(myPageMapper.myBoard(userNumber, criteria03)).orElseThrow(()->{
            throw new IllegalArgumentException("작성한 게시글이 없습니다.");
        });

    }

    //    전체 게시글 조회
    @Transactional(readOnly = true)
    public int getTotal(Long userNumber){
        return myPageMapper.selectTotal( userNumber);
    }

}
````

</div>
</details>

<details>
  <summary>MyPageMapper.java</summary>
  <div markdown="">

````java
@Mapper
public interface MyPageMapper {

//    작성글 조회
    public List<BoardVo> myBoard(@Param("userNumber")Long userNumber, @Param("criteria")Criteria03 criteria03);

    //    전제 게시글 조회
    public int selectTotal(Long userNumber);

}
````

</div>
</details>

<details>
  <summary>MyPageMapper.xml</summary>
  <div markdown="">

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.user.MyPageMapper">

    <select id="myBoard" resultType="boardVo">
        SELECT BOARD_NUMBER, BOARD_TITLE, BOARD_VIEW_CNT, BOARD_CONTENT,
        USER_NUMBER, USER_NICKNAME,
        BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME,
        USER_FILE_UPLOAD_PATH, USER_FILE_UUID, USER_FILE_NAME,
        (SELECT COUNT(BOARD_REPLY_NUMBER) FROM TBL_BOARD_REPLY BR WHERE S2.BOARD_NUMBER = BR.BOARD_NUMBER) REPLY_CNT
        FROM(
            SELECT ROWNUM AS RNUM, BOARD_NUMBER, BOARD_TITLE, BOARD_VIEW_CNT, BOARD_CONTENT,
            USER_NUMBER, USER_NICKNAME,
            BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME,
            USER_FILE_UPLOAD_PATH, USER_FILE_UUID, USER_FILE_NAME
            FROM(
                SELECT B.BOARD_NUMBER, BOARD_TITLE, BOARD_VIEW_CNT, BOARD_CONTENT,
                B.USER_NUMBER, USER_NICKNAME,
                J.BOARD_FILE_UPLOAD_PATH, J.BOARD_FILE_UUID, J.BOARD_FILE_NAME,
                UF.USER_FILE_UPLOAD_PATH, UF.USER_FILE_UUID, UF.USER_FILE_NAME
                FROM TBL_USER U JOIN TBL_BOARD B
                ON U.USER_NUMBER = B.USER_NUMBER
                LEFT JOIN (
                    SELECT BOARD_FILE_NUMBER, BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME, BOARD_NUMBER
                    FROM(
                        SELECT BOARD_FILE_NUMBER, BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME, BOARD_NUMBER,
                        RANK() OVER(PARTITION BY BOARD_NUMBER ORDER BY BOARD_FILE_NUMBER) RK
                        FROM TBL_BOARD_FILE
                    )
                WHERE RK = 1
                ) J ON B.BOARD_NUMBER = J.BOARD_NUMBER
                LEFT JOIN TBL_USER_FILE UF ON U.USER_NUMBER = UF.USER_NUMBER
                    WHERE B.USER_NUMBER = #{userNumber}
                ORDER BY B.BOARD_NUMBER DESC
            ) S1
             <![CDATA[
            WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
            ]]>
        ) S2
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}

    </select>

    <select id="selectTotal" resultType="_int">
        SELECT COUNT(BOARD_NUMBER) FROM TBL_BOARD
        WHERE USER_NUMBER = #{userNumber}
    </select>

</mapper>
````

</div>
</details>

<details>
  <summary>MyBoardLikeRestController.java</summary>
  <div markdown="">

````java
@RestController
@RequestMapping("/likes/*")
@RequiredArgsConstructor
public class MyBoardLikeRestController {

    private final MyBoardLikeService myBoardLikeService;

    // 좋아요 확인
    @GetMapping("/check")
    public List<Long> checkLike(HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        List<Long> likeList = myBoardLikeService.checkLike(userNumber);
        return likeList;
    }

    @PostMapping("/add")
    public void addLike(@RequestBody BoardLikeDto boardLikeDto, HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        boardLikeDto.setUserNumber(userNumber);
        System.out.println(userNumber+"회원 번호다~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
        System.out.println(boardLikeDto+"디티오다~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
        myBoardLikeService.addLike(boardLikeDto);
    }

    @DeleteMapping("/delete")
    public void deleteLike(@RequestBody BoardLikeDto boardLikeDto, HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        boardLikeDto.setUserNumber(userNumber);
        myBoardLikeService.deleteLike(boardLikeDto);

    }

}
````

</div>
</details>

<details>
  <summary>myboard.js</summary>
  <div markdown="">

````javascript


$(document).ready(function () {
  $(".button").click(function () {
    $(".button").removeClass("active");
    $(this).addClass("active");
  });
});



$(document).ready(function () {

  $.ajax({
    url: "/likes/check",
    type: "GET",
    contentType: "application/json",
    success: function (likeList) {
      console.log(likeList);

      // 좋아요 버튼들에 대한 처리
      $(".like").each(function () {
        var buttonImg = $(this);
        var boardNumber = buttonImg.val();

        if (likeList.includes(Number(boardNumber))) {
          buttonImg.addClass("active");
          buttonImg.css("background-image", "url('/img/heart2.png')");
        } else {
          buttonImg.removeClass("active");
          buttonImg.css("background-image", "url('/img/heart1.png')");
        }
      });
    }
  });



  $(".like").on('click', function () {
    console.log("like 버튼 클릭 !!!!");
    var buttonImg = $(this);
    var boardNumber = $(this).val();
    console.log(buttonImg);
    console.log(boardNumber);

    if (buttonImg.hasClass("active")) {
      $.ajax({
        url: "/likes/delete",
        type: "DELETE",
        contentType: "application/json",
        data: JSON.stringify({ boardNumber: boardNumber }),
        success: function(){
          console.log("빼기 성공");
        }
      });

      buttonImg.removeClass("active");
      buttonImg.css("background-image", "url('/img/heart1.png')");
    } else {
      $.ajax({
        url: "/likes/add",
        type: "POST",
        contentType: "application/json",
        data: JSON.stringify({ boardNumber: boardNumber }),
        success: function(){
          console.log("더하기 성공");
        }
      });

      buttonImg.addClass("active");
      buttonImg.css("background-image", "url('/img/heart2.png')");
    }
  });
});


$('.my-post').css("color", "#FFFFFF");
$('.my-post').css("background-color", "#222");
````

</div>
</details>

<details>
  <summary>myboard.html</summary>
  <div markdown="">

````html
<!DOCTYPE html>
<html lang="ko" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HairNada</title>
  <link rel="stylesheet" th:href="@{/css/user/myboard.css}" />
  <link rel="stylesheet" th:href="@{/css/reset.css}" />
  <link rel="stylesheet" th:href="@{/css/user/myPage.css}" />
  <link rel="stylesheet" th:href="@{/css/index/header.css}">
  <link rel="stylesheet" th:href="@{/css/index/footer.css}">
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" />

  <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
<header class="header" th:replace="fragment/header :: header"></header>
<header th:replace="/user/myPageMain :: myPageHeader"></header>
<div class="main-box">
  <div class="my-board-text">작성글</div>

  <!-- 리스트 -->
  <article class="holder">
    <div class="communityList cL" id="boardList">
      <th:block th:each="board : ${boardList}">
      <h1 th:if="${boardList == 0}" class="no-board-msg"> 아직 작성한 게시글이 없습니다 ! </h1>
      </th:block>
      <ul class="ListUl">
        <!-- 첫번째 -->
        <li class="ListLi" th:each="board : ${myList}">
          <div class="profile">
            <a href="#">
              <div class="profiles profile-img">
                <img class="profile-img-img" th:if="${board.userFileName == null}" src="https://www.studiopeople.kr/common/img/default_profile.png">
                <img class="profile-img-img" th:unless="${board.userFileName == null}" th:src="@{'/upload/' + ${board.userFileUploadPath} + '/th_' + ${board.userFileUuid} + '_' + ${board.userFileName}}">
              </div>
              <p class="profiles profile-nick" th:text="${board.UserNickName}"></p>
            </a>
            <div class="buttons">
              <!-- <button id="basketButton" type="button" class="basket">구매</button> -->
              <button type="button" class="like" th:value="${board.boardNumber}"
                      th:classappend="${board.likeCnt == 1 ? 'active' : ''}"
                      th:style="${board.likeCnt == 1 ? 'background-image:url(/img/heart2.png)' : ''}">하트</button>
            </div>
          </div>
          <a class="like-board-number" th:href="@{/board/communityRead(boardNumber=${board.boardNumber})}">
            <div class="img-list">
              <div  class="main-img">
                <img class="main-img-img" th:if="${board.boardFileName == null}" src="/img/no-image-box.png">
                <img class="main-img-img" th:unless="${board.boardFileName == null}" th:src="@{'/upload/' + ${board.boardFileUploadPath} + '/th_' + ${board.boardFileUuid} + '_' + ${board.boardFileName}}">
              </div>
<!--th:if="${board.boardFileName == null}"
<div th:if="${board.boardFileName == null}" class="main-img">-->
<!--                <img th:src="@{'/upload/' + ${board.boardFileUploadPath} + '/th_' + ${board.boardFileUuid} + '_' + ${board.boardFileName}}" alt="썸네일">-->
<!--              </div>-->

            </div>
          </a>
          <div class="titleAndCnt">
            <p class="community-title" th:text="${board.boardTitle}"></p>
            <div class="count">
                  <span class="reply">댓글
                    <span class="replyCnt" th:text="${board.replyCnt}"></span>
                  </span>
                  <span class="view">조회수
                <span class="viewCnt" th:text="${board.boardViewCnt}"></span>
                  </span>
            </div>
          </div>
        </li>

      </ul>
    </div>

    <!-- 페이징 처리 -->
    <div class="pagination">
      <ul>
        <a th:href="@{/user/myboard(page=${pageInfo.startPage - 1})}" class="prev" th:if="${pageInfo.prev}">
          <li>&laquo;</li>
        </a>

        <th:block th:each="i : ${#numbers.sequence(pageInfo.startPage, pageInfo.endPage)}">
          <a th:href="@{/user/myboard(page=${i})}" >
            <li class="active" th:text="${i}" th:if="${i == pageInfo.criteria.page}"></li>
            <li th:text="${i}" th:unless="${i == pageInfo.criteria.page}"></li>
          </a>
        </th:block>

        <a th:href="@{/user/myboard(page=${pageInfo.endPage + 1})}" class="next" th:if="${pageInfo.next}">
          <li>&raquo;</li>
        </a>
      </ul>
    </div>

  </article>
</div>
<footer class="footer" th:replace="fragment/footer :: footer"></footer>
<script src="https://code.jquery.com/jquery-3.6.4.js"></script>
<script th:src="@{/js/user/myboard.js}"></script>
<script th:src="@{/js/index/header.js}"></script>
</body>
</html>

````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img whidth="350" src="https://github.com/songjiho1/HairNada/assets/126428486/5664275d-b8d9-445f-acb8-e5c2c0267cfd"
</p>

</div>
</details>


***

## ✔️ MyPage(좋아요)
* 로그인 했을 때 사용이 가능하고, 내가 좋아요 한 게시글을 리스트로 뽑아준다.
* criteria를 이용한 페이징 처리
* 비동기 처리, 이벤트 위임 처리
* 5개의 카테고리로 좋아요 리스트도 5개로 나눠서 뽑아준다.
* Ajax를 이용한 좋아요, 좋아요 취소 처리
## 💻 code
<details>
  <summary>MyPageController.java</summary>
  <div markdown="">

````java
@Controller
@RequestMapping("/user/*")
@RequiredArgsConstructor
public class MyPageController {

  @GetMapping("/myLike")
    public void myLike(){

    }

}
````

</div>
</details>

<details>
  <summary>MyLikeRestController</summary>
  <div markdown="">

````java
@RestController
@RequiredArgsConstructor
@RequestMapping("/users/*")
@Slf4j
public class MyLikeRestController {
    private final MyLikeService myLikeService;

//    커뮤니티
    @GetMapping("/likeCommunity/{page}")
    public Map<String, Object> likeCommunity(HttpServletRequest req, @PathVariable("page") int page){
        Criteria11 criteria11 = new Criteria11();
        criteria11.setPage(page);
        Long userNum = (Long)req.getSession().getAttribute("userNumber");

        List<BoardVo> likeboard = myLikeService.likeCommunity(userNum, criteria11);
        Page11Vo pageinfo = new Page11Vo(criteria11, myLikeService.getTotal(userNum));

        Map<String, Object> data = new HashMap<>();

        data.put("likeboard", likeboard);
        data.put("pageinfo", pageinfo);

        System.out.println("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~" + data.toString());

        return data;
    }

//    스타일
    @GetMapping("/likeHair/{page}")
    public Map<String, Object> likeHair(HttpServletRequest req, @PathVariable("page") int page ){
        log.info("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
        Criteria11 criteria11 = new Criteria11();
        criteria11.setPage(page);
        Long userNum = (Long)req.getSession().getAttribute("userNumber");

        List<HairVo> likeStyle = myLikeService.likeHair(userNum, criteria11);
        Page11Vo pageinfo = new Page11Vo(criteria11, myLikeService.getTotal2(userNum));

        Map<String, Object> data = new HashMap<>();

        data.put("likeStyle", likeStyle);
        data.put("pageinfo", pageinfo);

        return data;
    }

//    미용실
    @GetMapping("/likeHairShop/{page}")
    public Map<String, Object> likeHairShop(HttpServletRequest req, @PathVariable("page") int page){
        Criteria11 criteria11 = new Criteria11();
        criteria11.setPage(page);
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        List<HairShopVo> likeShop = myLikeService.likeHairShop(userNumber, criteria11);
        Page11Vo pageinfo = new Page11Vo(criteria11, myLikeService.getTotal3(userNumber));

        Map<String, Object> data = new HashMap<>();
        data.put("likeShop", likeShop);
        data.put("pageinfo", pageinfo);

        return data;
    }

//    제품
    @GetMapping("/likeStore/{page}")
    public Map<String, Object> likeStore(HttpServletRequest req, @PathVariable("page")int page){
        Criteria11 criteria11 = new Criteria11();
        criteria11.setPage(page);
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        List<StoreVo> likeStore = myLikeService.likeStore(userNumber, criteria11);
        Page11Vo pageinfo = new Page11Vo(criteria11, myLikeService.getTotal4(userNumber));

        Map<String, Object> data = new HashMap<>();
        data.put("likeStore", likeStore);
        data.put("pageinfo", pageinfo);

        return data;
    }

//    케어샵
    @GetMapping("/likeCareShop/{page}")
    public Map<String, Object> likeCareShop(HttpServletRequest req, @PathVariable("page")int page){
        Criteria11 criteria11 = new Criteria11();
        criteria11.setPage(page);
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        List<CareShopVo> likeCare = myLikeService.likeCareShop(userNumber, criteria11);
        Page11Vo pageinfo = new Page11Vo(criteria11, myLikeService.getTotal5(userNumber));

        Map<String, Object> data = new HashMap<>();
        data.put("likeCare", likeCare);
        data.put("pageinfo", pageinfo);

        return data;
    }

}

````

</div>
</details>

<details>
  <summary>MyLikeMapper.java</summary>
  <div markdown="">

````java
@Mapper
public interface MyLikeMapper {

//    커뮤니티 좋아요
    public List<BoardVo> likeCommunity(@Param("userNumber")Long userNumber, @Param("criteria") Criteria11 criteria11);

//    커뮤니티 좋아요 페이징
    public int getTotal(Long userNumber);

//    헤어스타일 좋아요
    public List<HairVo> likeHair(@Param("userNumber")Long userNumber, @Param("criteria") Criteria11 criteria11 );

//    헤어스타일 좋아요 페이징
    public int getTotal2(Long userNumber);

//    미용실 좋아요
    public List<HairShopVo> likeHairShop(@Param("userNumber")Long userNumber, @Param("criteria")Criteria11 criteria11);

//    미용실 좋아요 페이징
    public int getTotal3(Long userNumber);

//    재품 좋아요
    public List<StoreVo> likeStore(@Param("userNumber")Long userNumber, @Param("criteria")Criteria11 criteria11);

//    제품 좋아요 페이징
    public int getTotal4(Long userNumber);

//    케어샵 좋아요
    public List<CareShopVo> likeCare(@Param("userNumber")Long userNumber, @Param("criteria")Criteria11 criteria11);

//    케어샵 페이징
    public int getTotal5(Long userNumber);

}
````

</div>
</details>

<details>
  <summary>MyLikeMapper.xml</summary>
  <div markdown="">

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.user.MyLikeMapper">
    
    <select id="likeCommunity">
        SELECT BOARD_NUMBER, BOARD_TITLE, BOARD_VIEW_CNT, BOARD_CONTENT,
        USER_NUMBER, USER_NICKNAME,
        BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME,
        USER_FILE_UPLOAD_PATH, USER_FILE_UUID, USER_FILE_NAME,
        (SELECT COUNT(BOARD_REPLY_NUMBER) FROM TBL_BOARD_REPLY BR WHERE S2.BOARD_NUMBER = BR.BOARD_NUMBER) REPLY_CNT
        FROM(
        SELECT ROWNUM AS RNUM, BOARD_NUMBER, BOARD_TITLE, BOARD_VIEW_CNT, BOARD_CONTENT,
        USER_NUMBER, USER_NICKNAME,
        BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME,
        USER_FILE_UPLOAD_PATH, USER_FILE_UUID, USER_FILE_NAME
        FROM(
        SELECT B.BOARD_NUMBER, BOARD_TITLE, BOARD_VIEW_CNT, BOARD_CONTENT,
        B.USER_NUMBER, USER_NICKNAME,
        J.BOARD_FILE_UPLOAD_PATH, J.BOARD_FILE_UUID, J.BOARD_FILE_NAME,
        UF.USER_FILE_UPLOAD_PATH, UF.USER_FILE_UUID, UF.USER_FILE_NAME
        FROM TBL_USER U JOIN TBL_BOARD B
        ON U.USER_NUMBER = B.USER_NUMBER
        LEFT JOIN (
        SELECT BOARD_FILE_NUMBER, BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME, BOARD_NUMBER
        FROM(
        SELECT BOARD_FILE_NUMBER, BOARD_FILE_UPLOAD_PATH, BOARD_FILE_UUID, BOARD_FILE_NAME, BOARD_NUMBER,
        RANK() OVER(PARTITION BY BOARD_NUMBER ORDER BY BOARD_FILE_NUMBER) RK
        FROM TBL_BOARD_FILE
        )
        WHERE RK = 1
        ) J ON B.BOARD_NUMBER = J.BOARD_NUMBER
        LEFT JOIN TBL_USER_FILE UF ON U.USER_NUMBER = UF.USER_NUMBER
        JOIN TBL_BOARD_LIKE BL ON BL.USER_NUMBER = #{userNumber} AND B.BOARD_NUMBER = BL.BOARD_NUMBER
        ORDER BY B.BOARD_NUMBER DESC
        ) S1
        <![CDATA[
        WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
        ]]>
        ) S2
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}
    </select>

    <select id="getTotal" resultType="_int">
        SELECT COUNT(BOARD_NUMBER) FROM TBL_BOARD_LIKE
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <select id="likeHair">
        SELECT HAIR_NUMBER, HAIR_NAME, HAIR_CONTENT,
        HAIR_FILE_UPLOAD_PATH, HAIR_FILE_UUID, HAIR_FILE_NAME, USER_NUMBER
        FROM (
        SELECT ROWNUM AS RNUM,
        HAIR_NUMBER,
        HAIR_NAME,
        HAIR_CONTENT,
        HAIR_FILE_UPLOAD_PATH,
        HAIR_FILE_UUID,
        HAIR_FILE_NAME,
        USER_NUMBER
        FROM (
        SELECT TH.HAIR_NUMBER,
        TH.HAIR_NAME,
        TH.HAIR_CONTENT,
        THF.HAIR_FILE_UPLOAD_PATH,
        THF.HAIR_FILE_UUID,
        THF.HAIR_FILE_NAME,
        THL.USER_NUMBER
        FROM TBL_HAIR TH
        JOIN TBL_HAIR_LIKE THL
        ON THL.USER_NUMBER = #{userNumber} AND TH.HAIR_NUMBER = THL.HAIR_NUMBER
        LEFT JOIN (
        SELECT HAIR_FILE_NUMBER, HAIR_FILE_NAME, HAIR_FILE_UPLOAD_PATH, HAIR_FILE_UUID, HAIR_NUMBER
        FROM (
        SELECT HAIR_FILE_NUMBER,
        HAIR_FILE_NAME,
        HAIR_FILE_UPLOAD_PATH,
        HAIR_FILE_UUID,
        HAIR_NUMBER,
        RANK() OVER(PARTITION BY HAIR_NUMBER ORDER BY HAIR_FILE_NUMBER) RK
        FROM TBL_HAIR_FILE
        )
        WHERE RK = 1
        ) THF ON TH.HAIR_NUMBER = THF.HAIR_NUMBER
        ) S1
        <![CDATA[
        WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
        ]]>
        ) S2
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}
    </select>

    <select id="getTotal2" resultType="int">
        SELECT COUNT(HAIR_NUMBER) FROM TBL_HAIR_LIKE
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <select id="likeHairShop">
        SELECT HAIR_SHOP_NUMBER, HAIR_SHOP_ADDRESS,
        HAIR_SHOP_NAME, HAIR_SHOP_CONTENT,
        HAIR_SHOP_FILE_UPLOAD_PATH, HAIR_SHOP_FILE_UUID,HAIR_SHOP_FILE_NAME, USER_NUMBER
        FROM (
        SELECT ROWNUM AS RNUM, HAIR_SHOP_NUMBER, HAIR_SHOP_ADDRESS,
        HAIR_SHOP_NAME, HAIR_SHOP_CONTENT,
        HAIR_SHOP_FILE_UPLOAD_PATH, HAIR_SHOP_FILE_UUID, HAIR_SHOP_FILE_NAME,USER_NUMBER
        FROM (
        SELECT THS.HAIR_SHOP_NUMBER, THS.HAIR_SHOP_ADDRESS,
        THS.HAIR_SHOP_NAME, THS.HAIR_SHOP_CONTENT,
        THSF.HAIR_SHOP_FILE_UPLOAD_PATH, THSF.HAIR_SHOP_FILE_UUID, THSF.HAIR_SHOP_FILE_NAME, THSL.USER_NUMBER
        FROM TBL_HAIR_SHOP THS
        JOIN TBL_HAIR_SHOP_LIKE THSL
        ON THSL.USER_NUMBER = #{userNumber} AND THS.HAIR_SHOP_NUMBER = THSL.HAIR_SHOP_NUMBER
        LEFT JOIN (
        SELECT HAIR_SHOP_FILE_NUMBER, HAIR_SHOP_FILE_NAME, HAIR_SHOP_FILE_UPLOAD_PATH, HAIR_SHOP_FILE_UUID, HAIR_SHOP_NUMBER
        FROM (
        SELECT HAIR_SHOP_FILE_NUMBER,
        HAIR_SHOP_FILE_NAME,
        HAIR_SHOP_FILE_UPLOAD_PATH,
        HAIR_SHOP_FILE_UUID,
        HAIR_SHOP_NUMBER,
        RANK() OVER(PARTITION BY HAIR_SHOP_NUMBER ORDER BY HAIR_SHOP_FILE_NUMBER) RK
        FROM TBL_HAIR_SHOP_FILE
        )
        WHERE RK = 1
        ) THSF ON THS.HAIR_SHOP_NUMBER = THSF.HAIR_SHOP_NUMBER
        )S1
        <![CDATA[
        WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
        ]]>
        ) S2
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}
    </select>

    <select id="getTotal3" resultType="int">
        SELECT COUNT(HAIR_SHOP_NUMBER) FROM TBL_HAIR_SHOP_LIKE
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <select id="likeStore">
        SELECT STORE_TITLE, STORE_PRICE, STORE_NUMBER,
        STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME,
        STORE_CATEGORY_NAME, USER_NUMBER ,STORE_CATEGORY_NUMBER
        FROM (
        SELECT ROWNUM AS RNUM, STORE_TITLE, STORE_PRICE,
        STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_NUMBER, STORE_FILE_NAME,
        STORE_CATEGORY_NAME, USER_NUMBER , STORE_CATEGORY_NUMBER
        FROM (
        SELECT TS.STORE_TITLE, TS.STORE_PRICE, TS.STORE_NUMBER,
        TSF.STORE_FILE_UPLOAD_PATH, TSF.STORE_FILE_UUID, TSF.STORE_FILE_NAME,
        TSC.STORE_CATEGORY_NAME, TSL.USER_NUMBER , TSC.STORE_CATEGORY_NUMBER
        FROM TBL_STORE TS
        JOIN TBL_STORE_LIKE TSL
        ON TSL.USER_NUMBER = #{userNumber} AND TS.STORE_NUMBER = TSL.STORE_NUMBER
        JOIN TBL_STORE_CATEGORY TSC
        ON TSC.STORE_CATEGORY_NUMBER = TS.STORE_CATEGORY_NUMBER
        LEFT JOIN (
        SELECT STORE_FILE_NUMBER, STORE_FILE_NAME, STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_NUMBER
        FROM (
        SELECT STORE_FILE_NUMBER, STORE_FILE_NAME, STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_NUMBER,
        RANK() OVER(PARTITION BY STORE_NUMBER ORDER BY STORE_FILE_NUMBER) RK
        FROM TBL_STORE_FILE
        )
        WHERE RK = 1
        ) TSF ON TSF.STORE_NUMBER = TS.STORE_NUMBER
        ) S1
        <![CDATA[
        WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
        ]]>
        ) S2
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}
    </select>

    <select id="getTotal4" resultType="int">
        SELECT COUNT(STORE_NUMBER) FROM TBL_STORE_LIKE
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <select id="likeCare">
        SELECT CARE_SHOP_NUMBER, CARE_SHOP_ADDRESS, CARE_SHOP_NAME, USER_NUMBER,
        CARE_SHOP_FILE_UPLOAD_PATH, CARE_SHOP_FILE_UUID, CARE_SHOP_FILE_NAME
        FROM (
        SELECT ROWNUM AS RNUM, CARE_SHOP_NUMBER, CARE_SHOP_ADDRESS, CARE_SHOP_NAME, USER_NUMBER,
        CARE_SHOP_FILE_UPLOAD_PATH, CARE_SHOP_FILE_UUID, CARE_SHOP_FILE_NAME
        FROM (
        SELECT TCS.CARE_SHOP_NUMBER, TCS.CARE_SHOP_ADDRESS, TCS.CARE_SHOP_NAME,
        TCL.USER_NUMBER, TCF.CARE_SHOP_FILE_UPLOAD_PATH, TCF.CARE_SHOP_FILE_UUID, TCF.CARE_SHOP_FILE_NAME
        FROM TBL_CARE_SHOP TCS
        JOIN TBL_CARE_SHOP_LIKE TCL ON TCL.USER_NUMBER = #{userNumber} AND TCS.CARE_SHOP_NUMBER = TCL.CARE_SHOP_NUMBER
        LEFT JOIN (
        SELECT CARE_SHOP_FILE_NUMBER, CARE_SHOP_FILE_NAME, CARE_SHOP_FILE_UPLOAD_PATH, CARE_SHOP_FILE_UUID, CARE_SHOP_NUMBER
        FROM (
        SELECT CARE_SHOP_FILE_NUMBER, CARE_SHOP_FILE_NAME, CARE_SHOP_FILE_UPLOAD_PATH, CARE_SHOP_FILE_UUID, CARE_SHOP_NUMBER,
        RANK() OVER(PARTITION BY CARE_SHOP_NUMBER ORDER BY CARE_SHOP_FILE_NUMBER) RK
        FROM TBL_CARE_SHOP_FILE
        )
        WHERE RK = 1
        )TCF ON TCF.CARE_SHOP_NUMBER = TCS.CARE_SHOP_NUMBER
        )S1
        <![CDATA[
        WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
        ]]>
        ) S2
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}
    </select>

    <select id="getTotal5" resultType="int">
        SELECT COUNT(CARE_SHOP_NUMBER) FROM TBL_CARE_SHOP_LIKE
        WHERE USER_NUMBER = #{userNumber}
    </select>

</mapper>
````

</div>
</details>

<details>
  <summary>myLike.js</summary>
  <div markdown="">

````javascript
$(document).ready(function () {
  $("#my-community-text").children().first().addClass("selected");
  $("#my-hairshop-text").children().first().removeClass("selected");
  $("#my-product-text").children().first().removeClass("selected");
  $("#my-style-text").children().first().removeClass("selected");
  $("#my-careshop-text").children().first().removeClass("selected");

  $('.pagination').on('click', '.li__like', function (e){
    e.preventDefault();

    let number = $(this).text();
    communityPage(number);
  });

  $('.pagination').on('click', '.li__hair', function (e){
    e.preventDefault();

    let number = $(this).text();
    hairPage(number);
  });

  $('.pagination').on('click', '.li__hair_shop', function (e){
    e.preventDefault();

    let number = $(this).text();
    hairShopPage(number);
  });

  $('.pagination').on('click', '.li_store', function (e){
    e.preventDefault();

    let number = $(this).text();
    storePage(number);
  });

  $('.pagination').on('click', '.li_care', function (e){
    e.preventDefault();

    let number = $(this).text();
    careShopPage(number);
  });


});

// 좋아요 이미지 처리
// function LikeImg() {
//   $(".communityList").ready(function () {
//     $(".buttons").click(function () {
//       // console.log("클릭 한다잇");
//       var buttonImg = $(this).find(".like");
//
//       if (buttonImg.hasClass("active")) {
//         buttonImg.removeClass("active");
//         buttonImg.css("background-image", "url('../img/heart2.png')");
//       } else {
//         buttonImg.addClass("active");
//         buttonImg.css("background-image", "url('../img/heart1.png')");
//       }
//     });
//   });
// }

// 커뮤니티 좋아요 모음
function communityPage(page) {
  if(!page){
    page = 1;
  }

  let tagList = '';
  $.ajax({
    url: `/users/likeCommunity/${page}`,
    type: "GET",
    success: function(result){
      tagList = getCommunity(result.likeboard);
      $(".communityList").html(tagList);
      communityCancle();
      let pageNum = '';
      let pageinfo = result.pageinfo;

      if(pageinfo.prev){
        pageNum += `<li class="li__like"><a href="#" class="prev">&laquo;</a></li>`;
      }

      for(let i= pageinfo.startPage; i<=pageinfo.endPage; i++){
        if(pageinfo.criteria.page == i){
          pageNum += `<li class="li__like"><a href="#" class="active">${i}</a></li>`;
        }else{
          pageNum += `<li class="li__like"><a href="#" >${i}</a></li>`;
        }
      }

      if(pageinfo.next){
        pageNum += `<li class="li__like"><a href="#" class="next">&raquo;</a></li>`;
      }

      $('.pagination ul').html(pageNum);
    }
  });


}

communityPage();

$("#my-community-text").on("click", function(){
  communityPage();

});

// 미용실 좋아요 모음
$("#my-hairshop-text").on("click", function () {
  hairShopPage(1);
});

// 제품 좋아요 모음
$("#my-product-text").on("click", function () {
  storePage(1);

});

// 헤어스타일 좋아요
$("#my-style-text").on("click", function () {
  // $(".communityList").html(getStyle);
  hairPage(1);
});

// 케어샵 좋아요
$("#my-careshop-text").on("click", function(){
  careShopPage(1);
});

// 헤어스타일 좋아요 ajax
function hairPage(page){
  let tagList = '';
  $.ajax({
    url: `/users/likeHair/${page}`,
    type: "GET",
    success: function(result){
      tagList = getStyle(result.likeStyle);
      $(".communityList").html(tagList);
      hairCancle();

      let pageNum = '';
      let pageinfo = result.pageinfo;

      if(pageinfo.prev){
        pageNum += `<li class="li__hair"><a href="#" class="prev">&laquo;</a></li>`;
      }

      for(let i= pageinfo.startPage; i<=pageinfo.endPage; i++){
        if(pageinfo.criteria.page == i){
          pageNum += `<li class="li__hair"><a href="#" class="active">${i}</a></li>`;
        }else{
          pageNum += `<li class="li__hair"><a href="#" >${i}</a></li>`;
        }
      }

      if(pageinfo.next){
        pageNum += `<li class="li__hair"><a href="#" class="next">&raquo;</a></li>`;
      }

      $('.pagination ul').html(pageNum);
    }
  });

  // $(document).ready(function () {
  //   $("#likeButton").click(function () {
  //     console.log("버튼이 클릭되었습니다.");
  //     // 추가적인 로직을 이곳에 작성할 수 있습니다.
  //   });
  // });
}

// 제품 좋아요
function storePage(page){
  let tagList = '';
  $.ajax({
    url: `/users/likeStore/${page}`,
    type: "GET",
    success: function (result) {
      tagList = getProduct(result.likeStore);
      $(".communityList").html(tagList);
      productCancle();

      // 장바구니 클릭시 나타나는 문구
      $(".basket").click(function () {
        alert("장바구니에 추가하였습니다!");
      });


      let pageNum = '';
      let pageinfo = result.pageinfo;



      if (pageinfo.prev) {
        pageNum += `<li class="li_store"><a href="#" class="prev">&laquo;</a></li>`;
      }

      for (let i = pageinfo.startPage; i <= pageinfo.endPage; i++) {
        if (pageinfo.criteria.page == i) {
          pageNum += `<li class="li_store"><a href="#" class="active">${i}</a></li>`;
        } else {
          pageNum += `<li class="li_store"><a href="#" >${i}</a></li>`;
        }
      }

      if (pageinfo.next) {
        pageNum += `<li class="li_store"><a href="#" class="next">&raquo;</a></li>`;
      }

      $('.pagination ul').html(pageNum);
    }
  });
}



// 미용실 좋아요 모음
function hairShopPage(page) {
  let tagList = '';
  $.ajax({
    url: `/users/likeHairShop/${page}`,
    type: "GET",
    success: function (result) {
      tagList = getHairShop(result.likeShop);
      $(".communityList").html(tagList);
      hairShopCancle();

      let pageNum = '';
      let pageinfo = result.pageinfo;

      if (pageinfo.prev) {
        pageNum += `<li class="li__hair_shop"><a href="#" class="prev">&laquo;</a></li>`;
      }

      for (let i = pageinfo.startPage; i <= pageinfo.endPage; i++) {
        if (pageinfo.criteria.page == i) {
          pageNum += `<li class="li__hair_shop"><a href="#" class="active">${i}</a></li>`;
        } else {
          pageNum += `<li class="li__hair_shop"><a href="#" >${i}</a></li>`;
        }
      }

      if (pageinfo.next) {
        pageNum += `<li class="li__hair_shop"><a href="#" class="next">&raquo;</a></li>`;
      }

      $('.pagination ul').html(pageNum);
    }
  });
}

// 케어샵 좋아요 모음
function careShopPage(page) {
  let tagList = '';
  $.ajax({
    url: `/users/likeCareShop/${page}`,
    type: "GET",
    success: function (result) {
      tagList = getCareShop(result.likeCare);
      $(".communityList").html(tagList);
      careShopCancle();

      let pageNum = '';
      let pageinfo = result.pageinfo;

      if (pageinfo.prev) {
        pageNum += `<li class="li_care"><a href="#" class="prev">&laquo;</a></li>`;
      }

      for (let i = pageinfo.startPage; i <= pageinfo.endPage; i++) {
        if (pageinfo.criteria.page == i) {
          pageNum += `<li class="li_care"><a href="#" class="active">${i}</a></li>`;
        } else {
          pageNum += `<li class="li_care"><a href="#" >${i}</a></li>`;
        }
      }

      if (pageinfo.next) {
        pageNum += `<li class="li_care"><a href="#" class="next">&raquo;</a></li>`;
      }

      $('.pagination ul').html(pageNum);
    }
  });
}


// 커뮤니티 좋아요
function getCommunity(obj) {
  console.log(obj)
  let text = '';

  if (obj.length === 0) {
    text += `
      <tbody style="margin: 80px auto;">
        <tr>
          <td colspan="5" class="null-text">좋아요한 게시글이 없습니다.</td>
        </tr>
      </tbody>`;
  } else {

    text += `<ul class="ListUl">`;

    for (let i = 0; i < obj.length; i++) {
      text += `
      <!-- 첫번째 -->
      <li class="ListLi">
        <div class="profile">
          <a href="#">
                <div ${obj[i].userFileName ? 'style="display: none;"' : ''} class="profiles profile-img">
                  <img src="https://www.studiopeople.kr/common/img/default_profile.png" alt="임시 썸네일" class="profile-img-img"/>
                </div>
                <div ${obj[i].userFileName ? '' : 'style="display: none;"'} class="profiles profile-img">
                  <img class="profile-img-img" src="/upload/${obj[i].userFileUploadPath}/th_${obj[i].userFileUuid}_${obj[i].userFileName}" alt="">
                </div>
            <p class="profiles profile-nick">${obj[i].userNickName}</p>
          </a>
          <div class="buttons">
            <!-- <button id="basketButton" type="button" class="basket">구매</button> -->
            <button type="button" class="like" value="${obj[i].boardNumber}">하트</button>
          </div>
        </div>
        <a href="/board/communityRead?boardNumber=${obj[i].boardNumber}">
          <div class="img-list">
            <div ${obj[i].boardFileName ? 'style="display: none;"' : ''} class="main-img">
             <img src="/img/no-image-box.png" alt="썸네일">
            </div>
            <div ${obj[i].boardFileName ? '' : 'style="display: none;"'} class="main-img">
              <img src="/upload/${obj[i].boardFileUploadPath}/th_${obj[i].boardFileUuid}_${obj[i].boardFileName}"/>           
            </div>
          </div>
        </a>
        <div class="titleAndCnt">
          <p class="community-title">${obj[i].boardTitle}</p>
          <div class="count">
            <span class="reply"
              >댓글 <span class="replyCnt">${obj[i].replyCnt}</span></span
            >
            <span class="view"
              >조회수 <span class="viewCnt" >${obj[i].boardViewCnt}</span></span
            >
          </div>
        </div>
      </li>
      `;
    }
  }
  text+= `</ul>`;

  return text;
}

// 미용실 좋아요
function getHairShop(obj) {
  console.log(obj)
  let text = '';

  if (obj.length === 0) {
    text += `
      <tbody style="margin: 80px auto;">
        <tr>
          <td colspan="5" class="null-text">좋아요한 미용실이 없습니다.</td>
        </tr>
      </tbody>`;
  } else {

    text += `<ul class="ListUl">`;

    for (let i = 0; i < obj.length; i++) {
      text += `
      <li class="ListLi">
          <a href="/hairshop/read?hairShopNumber=${obj[i].hairShopNumber}">
              <div class="img-list">
                  <div ${obj[i].hairShopFileName ? 'style="display: none;"' : ''} class="main-img">
                   <img src="/img/no-image-box.png" alt="썸네일">
                  </div>
                  <div ${obj[i].hairShopFileName ? '' : 'style="display: none;"'} class="main-img">
                    <img src="/upload/${obj[i].hairShopFileUploadPath}/th_${obj[i].hairShopFileUuid}_${obj[i].hairShopFileName}" alt="">          
                  </div>
              </div>
          </a>
          <div class="titleAndBtn">
              <p class="shop-title">${obj[i].hairShopName}</p>
              <div class="buttons">
                  <button type="button" class="like" value="${obj[i].hairShopNumber}">하트</button>
              </div>
          </div>
          <div class="address-box">
              <span class="address">${obj[i].hairShopAddress}</span>
          </div>
      </li>
  `;
    }
  }
  text+= `</ul>`;

  return text;
}

function getCareShop(obj) {
  console.log(obj)
  let text = '';

  if (obj.length === 0) {
    text += `
      <tbody style="margin: 80px auto;">
        <tr>
          <td colspan="5" class="null-text">좋아요한 케어샵이 없습니다.</td>
        </tr>
      </tbody>`;
  } else {

    text += `<ul class="ListUl">`;

    for (let i = 0; i < obj.length; i++) {
      text += `
      <li class="ListLi">
          <a href="/read?careShopNumber=${obj[i].careShopNumber}">
              <div class="img-list">
                  <div ${obj[i].careShopFileName ? 'style="display: none;"' : ''} class="main-img">
                   <img src="/img/no-image-box.png" alt="썸네일">
                  </div>
                  <div ${obj[i].careShopFileName ? '' : 'style="display: none;"'} class="main-img">
                    <img src="/upload/${obj[i].careShopFileUploadPath}/th_${obj[i].careShopFileUuid}_${obj[i].careShopFileName}" alt="썸네일">
                  </div>
              </div>
          </a>
          <div class="titleAndBtn">
              <p class="shop-title">${obj[i].careShopName}</p>
              <div class="buttons">
                  <button type="button" class="like" value="${obj[i].careShopNumber}">하트</button>
              </div>
          </div>
          <div class="address-box">
              <span class="address">${obj[i].careShopAddress}</span>
          </div>
      </li>
  `;
    }
  }
  text+= `</ul>`;

  return text;
}



function getProduct(obj) {
  console.log(obj)
  let text = '';

  if (obj.length === 0) {
    text += `
      <tbody style="margin: 80px auto;">
        <tr>
          <td colspan="5" class="null-text">좋아요한 제품이 없습니다.</td>
        </tr>
      </tbody>`;
  } else {
  text += `<ul class="ListUl">`;

  for(let i=0; i<obj.length; i++) {
      text += `
            <!-- 첫번째 -->
            <li class="ListLi">
              <a href="/store/productRead?storeNumber=${obj[i].storeNumber}">
                <div class="img-list">
                  <div class="main-img">
                    <div ${obj[i].storeFileName ? 'style="display: none;"' : ''} class="main-img">
                     <img src="/img/no-image-box.png" alt="썸네일">
                    </div>
                    <div ${obj[i].storeFileName ? '' : 'style="display: none;"'} class="main-img">
                      <img
                      src="/upload/${obj[i].storeFileUploadPath}/th_${obj[i].storeFileUuid}_${obj[i].storeFileName}"
                      alt="제품 이미지"
                    />                    
                    </div>   
                  </div>
                </div>
              </a>
              <div class="titleAndBnt">
                <p class="product-title">${obj[i].storeTitle}</p>
                <div class="profile">
                  <div class="buttons">
                    <button type="button" class="like" value="${obj[i].storeNumber}">하트</button>
                  </div>
                </div>
              </div>
              <div class="productInformation">
                <p class="productCate">${obj[i].storeCategoryName}</p>
                <p class="productPrice">₩ <span class="price">${obj[i].storePrice}</span></p>
              </div>
            </li>

            
  `;
    }
  }
  text+= `</ul>`;

  return text;
}

function getStyle(obj) {
  console.log(obj)
  let text = '';

  if (obj.length === 0) {
    text += `
      <tbody style="margin: 80px auto;">
        <tr>
          <td colspan="5" class="null-text">좋아요한 스타일이 없습니다.</td>
        </tr>
      </tbody>`;
  } else {

    text += `<ul class="ListUl">`;

    for (let i = 0; i < obj.length; i++) {
      text += `
            <!-- 첫번째 -->
            <li class="ListLi">
              <a href="/hair/hairStyleRead?hairNumber=${obj[i].hairNumber}">
                <div class="img-list">
                  <div ${obj[i].hairFileName ? 'style="display: none;"' : ''} class="main-img">
                   <img src="/img/no-image-box.png" alt="썸네일">
                  </div>
                  <div ${obj[i].hairFileName ? '' : 'style="display: none;"'} class="main-img">
                    <img src="/upload/${obj[i].hairFileUploadPath}/th_${obj[i].hairFileUuid}_${obj[i].hairFileName}" alt="헤어스타일">
                  </div>
                </div>
              </a>
              <div class="hairTitle">
                <p class="product-title">${obj[i].hairName}</p>
                <div class="buttons">
                  <button type="button" class="like" value="${obj[i].hairNumber}">하트</button>
                </div>
              </div>
            </li>

  `;
    }
  }
  text+= `</ul>`;

  return text;
}

let hairBtn = document.getElementById("my-hairshop-text");
let careBtn = document.getElementById("my-careshop-text");
let productBtn = document.getElementById("my-product-text");
let styleBtn = document.getElementById("my-style-text");
let communityBtn = document.getElementById("my-community-text");

hairBtn.addEventListener("click", function () {
  hairBtn.querySelector(".active-banner").classList.add("selected");
  productBtn.querySelector(".active-banner").classList.remove("selected");
  styleBtn.querySelector(".active-banner").classList.remove("selected");
  communityBtn.querySelector(".active-banner").classList.remove("selected");
  careBtn.querySelector(".active-banner").classList.remove("selected");
});

productBtn.addEventListener("click", function () {
  productBtn.querySelector(".active-banner").classList.add("selected");
  hairBtn.querySelector(".active-banner").classList.remove("selected");
  styleBtn.querySelector(".active-banner").classList.remove("selected");
  communityBtn.querySelector(".active-banner").classList.remove("selected");
  careBtn.querySelector(".active-banner").classList.remove("selected");
});

styleBtn.addEventListener("click", function () {
  styleBtn.querySelector(".active-banner").classList.add("selected");
  productBtn.querySelector(".active-banner").classList.remove("selected");
  hairBtn.querySelector(".active-banner").classList.remove("selected");
  communityBtn.querySelector(".active-banner").classList.remove("selected");
  careBtn.querySelector(".active-banner").classList.remove("selected");
});

communityBtn.addEventListener("click", function () {
  communityBtn.querySelector(".active-banner").classList.add("selected");
  productBtn.querySelector(".active-banner").classList.remove("selected");
  styleBtn.querySelector(".active-banner").classList.remove("selected");
  hairBtn.querySelector(".active-banner").classList.remove("selected");
  careBtn.querySelector(".active-banner").classList.remove("selected");
});

careBtn.addEventListener("click", function () {
  careBtn.querySelector(".active-banner").classList.add("selected");
  productBtn.querySelector(".active-banner").classList.remove("selected");
  styleBtn.querySelector(".active-banner").classList.remove("selected");
  hairBtn.querySelector(".active-banner").classList.remove("selected");
  communityBtn.querySelector(".active-banner").classList.remove("selected");
});






// 커뮤니티 좋아요 처리
function communityCancle() {
  // 좋아요 취소 처리
  $(document).ready(function () {
    $(".button").click(function () {
      $(".button").removeClass("active");
      $(this).addClass("active");
    });
  });

  $(document).ready(function () {
    $.ajax({
      url: "/likes/check",
      type: "GET",
      contentType: "application/json",
      success: function (likeList) {
        console.log(likeList);

        // 좋아요 버튼들에 대한 처리
        $(".like").each(function () {
          var buttonImg = $(this);
          var boardNumber = buttonImg.val();

          if (likeList.includes(Number(boardNumber))) {
            buttonImg.addClass("active");
            buttonImg.css("background-image", "url('/img/heart2.png')");
          } else {
            buttonImg.removeClass("active");
            buttonImg.css("background-image", "url('/img/heart1.png')");
          }
        });
      }
    });


    $(".like").on('click', function () {
      console.log("like 버튼 클릭 !!!!");
      var buttonImg = $(this);
      var boardNumber = $(this).val();
      console.log(buttonImg);
      console.log(boardNumber);

      if (buttonImg.hasClass("active")) {
        $.ajax({
          url: "/likes/delete",
          type: "DELETE",
          contentType: "application/json",
          data: JSON.stringify({boardNumber: boardNumber}),
          success: function () {
            console.log("빼기 성공");
          }
        });

        buttonImg.removeClass("active");
        buttonImg.css("background-image", "url('/img/heart1.png')");
      } else {
        $.ajax({
          url: "/likes/add",
          type: "POST",
          contentType: "application/json",
          data: JSON.stringify({boardNumber: boardNumber}),
          success: function () {
            console.log("더하기 성공");
          }
        });

        buttonImg.addClass("active");
        buttonImg.css("background-image", "url('/img/heart2.png')");
      }
    });
  });
}


// 미용실 좋아요 처리
function hairShopCancle() {
  // 좋아요 취소 처리
  $(document).ready(function () {
    $(".button").click(function () {
      $(".button").removeClass("active");
      $(this).addClass("active");
    });
  });

  $(document).ready(function () {
    $.ajax({
      url: "/hairshopLike/check",
      type: "GET",
      contentType: "application/json",
      success: function (likeList) {
        console.log(likeList);

        // 좋아요 버튼들에 대한 처리
        $(".like").each(function () {
          var buttonImg = $(this);
          var hairShopNumber = buttonImg.val();

          if (likeList.includes(Number(hairShopNumber))) {
            buttonImg.addClass("active");
            buttonImg.css("background-image", "url('/img/heart2.png')");
          } else {
            buttonImg.removeClass("active");
            buttonImg.css("background-image", "url('/img/heart1.png')");
          }
        });
      }
    });


    $(".like").on('click', function () {
      console.log("like 버튼 클릭 !!!!");
      var buttonImg = $(this);
      var hairShopNumber = $(this).val();
      console.log(buttonImg);
      console.log(hairShopNumber);

      if (buttonImg.hasClass("active")) {
        $.ajax({
          url: "/hairshopLike/subtract",
          type: "DELETE",
          contentType: "application/json",
          data: JSON.stringify({hairShopNumber: hairShopNumber}),
          success: function () {
            console.log("빼기 성공");
          }
        });

        buttonImg.removeClass("active");
        buttonImg.css("background-image", "url('/img/heart1.png')");
      } else {
        $.ajax({
          url: "/hairshopLike/add",
          type: "POST",
          contentType: "application/json",
          data: JSON.stringify({hairShopNumber: hairShopNumber}),
          success: function () {
            console.log("더하기 성공");
          }
        });

        buttonImg.addClass("active");
        buttonImg.css("background-image", "url('/img/heart2.png')");
      }
    });
  });
}

// 케어샵 좋아요 처리
function careShopCancle() {
  // 좋아요 취소 처리
  $(document).ready(function () {
    $(".button").click(function () {
      $(".button").removeClass("active");
      $(this).addClass("active");
    });
  });

  $(document).ready(function () {
    $.ajax({
      url: "/careshopLike/check",
      type: "GET",
      contentType: "application/json",
      success: function (likeList) {
        console.log(likeList);

        // 좋아요 버튼들에 대한 처리
        $(".like").each(function () {
          var buttonImg = $(this);
          var careShopNumber = buttonImg.val();

          if (likeList.includes(Number(careShopNumber))) {
            buttonImg.addClass("active");
            buttonImg.css("background-image", "url('/img/heart2.png')");
          } else {
            buttonImg.removeClass("active");
            buttonImg.css("background-image", "url('/img/heart1.png')");
          }
        });
      }
    });


    $(".like").on('click', function () {
      console.log("like 버튼 클릭 !!!!");
      var buttonImg = $(this);
      var careShopNumber = $(this).val();
      console.log(buttonImg);
      console.log(careShopNumber);

      if (buttonImg.hasClass("active")) {
        $.ajax({
          url: "/careshopLike/subtract",
          type: "DELETE",
          contentType: "application/json",
          data: JSON.stringify({careShopNumber: careShopNumber}),
          success: function () {
            console.log("빼기 성공");
          }
        });

        buttonImg.removeClass("active");
        buttonImg.css("background-image", "url('/img/heart1.png')");
      } else {
        $.ajax({
          url: "/careshopLike/add",
          type: "POST",
          contentType: "application/json",
          data: JSON.stringify({careShopNumber: careShopNumber}),
          success: function () {
            console.log("더하기 성공");
          }
        });

        buttonImg.addClass("active");
        buttonImg.css("background-image", "url('/img/heart2.png')");
      }
    });
  });
}

// 제품 좋아요 처리
function productCancle() {
  // 좋아요 취소 처리
  $(document).ready(function () {
    $(".button").click(function () {
      $(".button").removeClass("active");
      $(this).addClass("active");
    });
  });

  $(document).ready(function () {
    $.ajax({
      url: "/storeLike/check",
      type: "GET",
      contentType: "application/json",
      success: function (likeList) {
        console.log(likeList);

        // 좋아요 버튼들에 대한 처리
        $(".like").each(function () {
          var buttonImg = $(this);
          var storeNumber = buttonImg.val();

          if (likeList.includes(Number(storeNumber))) {
            buttonImg.addClass("active");
            buttonImg.css("background-image", "url('/img/heart2.png')");
          } else {
            buttonImg.removeClass("active");
            buttonImg.css("background-image", "url('/img/heart1.png')");
          }
        });
      }
    });


    $(".like").on('click', function () {
      console.log("like 버튼 클릭 !!!!");
      var buttonImg = $(this);
      var storeNumber = $(this).val();
      console.log(buttonImg);
      console.log(storeNumber);

      if (buttonImg.hasClass("active")) {
        $.ajax({
          url: "/storeLike/subtract",
          type: "DELETE",
          contentType: "application/json",
          data: JSON.stringify({storeNumber: storeNumber}),
          success: function () {
            console.log("빼기 성공");
          }
        });

        buttonImg.removeClass("active");
        buttonImg.css("background-image", "url('/img/heart1.png')");
      } else {
        $.ajax({
          url: "/storeLike/add",
          type: "POST",
          contentType: "application/json",
          data: JSON.stringify({storeNumber: storeNumber}),
          success: function () {
            console.log("더하기 성공");
          }
        });

        buttonImg.addClass("active");
        buttonImg.css("background-image", "url('/img/heart2.png')");
      }
    });
  });
}

// 스타일 좋아요 처리
function hairCancle() {
  // 좋아요 취소 처리
  $(document).ready(function () {
    $(".button").click(function () {
      $(".button").removeClass("active");
      $(this).addClass("active");
    });
  });

  $(document).ready(function () {
    $.ajax({
      url: "/hairLike/check",
      type: "GET",
      contentType: "application/json",
      success: function (likeList) {
        console.log(likeList);

        // 좋아요 버튼들에 대한 처리
        $(".like").each(function () {
          var buttonImg = $(this);
          var hairNumber = buttonImg.val();

          if (likeList.includes(Number(hairNumber))) {
            buttonImg.addClass("active");
            buttonImg.css("background-image", "url('/img/heart2.png')");
          } else {
            buttonImg.removeClass("active");
            buttonImg.css("background-image", "url('/img/heart1.png')");
          }
        });
      }
    });


    $(".like").on('click', function () {
      console.log("like 버튼 클릭 !!!!");
      var buttonImg = $(this);
      var hairNumber = $(this).val();
      console.log(buttonImg);
      console.log(hairNumber);

      if (buttonImg.hasClass("active")) {
        $.ajax({
          url: "/hairLike/subtract",
          type: "DELETE",
          contentType: "application/json",
          data: JSON.stringify({hairNumber: hairNumber}),
          success: function () {
            console.log("빼기 성공");
          }
        });

        buttonImg.removeClass("active");
        buttonImg.css("background-image", "url('/img/heart1.png')");
      } else {
        $.ajax({
          url: "/hairLike/add",
          type: "POST",
          contentType: "application/json",
          data: JSON.stringify({hairNumber: hairNumber}),
          success: function () {
            console.log("더하기 성공");
          }
        });

        buttonImg.addClass("active");
        buttonImg.css("background-image", "url('/img/heart2.png')");
      }
    });
  });
}

$('.my-like').css("color", "#FFFFFF");
$('.my-like').css("background-color", "#222");
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/1ba4570f-d908-4440-ab48-00e365d23d9a">
</P>

</div>
</details>
