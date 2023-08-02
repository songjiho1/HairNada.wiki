# 📌 Member
## ✔️ MyPage(장바구니)
* DB에 저장된 장바구니 목록을 뽑아준다.
* 체크박스를 이용한 구매 선택
* 구매하기 버튼을 누르면 결제 창으로 이동
## 💻 code
<details>
  <summary>MyPageController.java</summary>
  <div markdown="">

````java
@Controller
@RequestMapping("/user/*")
@RequiredArgsConstructor
public class MyPageController {

    // 장바구니에 담긴 상품 조회하기
    @GetMapping("/myBasket")
    public void myBasket(){

    }

}
````

</div>
</details>

<details>
  <summary>BasketRestController.java</summary>
  <div markdown="">

````java
@RestController
@RequestMapping("/myBasket/*")
@RequiredArgsConstructor
public class BasketRestController {
    private final BasketService basketService;

    // 장바구니에 담긴 상품 조회하기
    @GetMapping("/list")
    public List<BasketVo> selectAll(HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        List<BasketVo> basketList = basketService.findAll(userNumber);

        return basketList;
    }

    // 장바구니에 상품 추가하기는 상품 페이지에서 컨트롤러 태우기

    // 장바구니에 담긴 상품의 개수 변경하기는 상품 페이지에서 컨트롤러 태우기

    // 장바구니에 담긴 상품 삭제하기
    @DeleteMapping("/remove")
    public void remove(@RequestBody Long[] basketNumbers){
        for (Long basketNumber : basketNumbers) {
            basketService.remove(basketNumber);
        }
    }

    // 30일이 지나면 자동 삭제
    @DeleteMapping("/removeAfter30")
    public void checkRemove(){
        basketService.removeAfter30();
    }

    // 장바구니에 담긴 상품 개수
    @GetMapping("/count")
    public int count(HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        return basketService.count(userNumber);
    }

    // 결제 직전 상품 개수 업데이트하기
    @PatchMapping("/modifyCount")
    public void modify(@RequestBody List<BasketDto> basketList){
        for(BasketDto basketDto : basketList){
            Long count = 0L;
            count = basketDto.getBasketCnt();
            System.out.println("@#@#@#" + count);
            basketService.modifyCount(basketDto);
        }
    }

}
````

</div>
</details>

<details>
  <summary>BasketService.java</summary>
  <div markdown="">

````java
@Service
@RequiredArgsConstructor
@Transactional
public class BasketService {
    private final BasketMapper basketMapper;

    // 장바구니에서 상품 조회
    @Transactional(readOnly = true)
    public List<BasketVo> findAll(Long userNumber){
        if(userNumber == null){
            throw new IllegalArgumentException("사용자가 존재하지 않습니다.");
        }
        return basketMapper.selectAll(userNumber);
    }

    // 장바구니에 상품 추가
    public void register(BasketDto basketDto){
        if(basketDto == null){
            throw new IllegalArgumentException("장바구니 정보가 없습니다.");
        }
        basketMapper.insert(basketDto);
    }

    // 장바구니 상품 개수 변경
    public void modify(Long storeNumber, Long userNumber){
        if(storeNumber == null || userNumber == null){
            throw new IllegalArgumentException("상품 정보 혹은 회원 정보가 없습니다.");
        }
        basketMapper.update(storeNumber, userNumber);
    }

    // 장바구니에서 상품 삭제
    public void remove(Long basketNumber){
        if(basketNumber == null){
            throw new IllegalArgumentException("장바구니에 상품이 없습니다.");
        }
        basketMapper.delete(basketNumber);
    }

    // 30일이 지나면 자동 삭제
    public void removeAfter30(){
        basketMapper.deleteAfter30();
    }

    // 장바구니에 담간 상품 개수
    @Transactional(readOnly = true)
    public int count(Long userNumber){
        return basketMapper.count(userNumber);
    }

    // 결제 직전 상품 개수 업데이트하기
    public void modifyCount(BasketDto basketDto){
        if(basketDto == null){
            throw new IllegalArgumentException("장바구니에 상품이 없습니다.");
        }
        basketMapper.updateCount(basketDto);
    }

}
````

</div>
</details>

<details>
  <summary>BasketMapper.java</summary>
  <div markdown="">

````java
@Mapper
public interface BasketMapper {
    // 장바구니에서 상품 조회
    public List<BasketVo> selectAll(Long userNumber);

    // 장바구니에 상품 추가
    public void insert(BasketDto basketDto);

    // 장바구니 상품 개수 변경
    public void update(Long storeNumber, Long userNumber);

    // 장바구니에서 상품 삭제
    public void delete(Long basketNumber);

    // 30일 지나면 자동 삭제
    public void deleteAfter30();

    // 장바구니에 담긴 상품 개수
    public int count(Long userNumber);

    // 결제 직전 상품 개수 업데이트하기
    public void updateCount(BasketDto basketDto);
}
````

</div>
</details>

<details>
  <summary>BasketMapper.xml</summary>
  <div markdown="">

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.user.BasketMapper">

    <!-- 장바구니에 담은 상품 조회하기 -->
    <select id="selectAll" resultType="BasketVo">
        SELECT BASKET_NUMBER, BASKET_CNT, B.STORE_NUMBER, U.USER_NUMBER,
               STORE_TITLE, STORE_PRICE,
               STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
        FROM TBL_USER U
                 JOIN TBL_BASKET B ON U.USER_NUMBER = B.USER_NUMBER
                 LEFT JOIN (
            SELECT STORE_TITLE, STORE_PRICE, STORE_FILE_NUMBER, S.STORE_NUMBER,
                   STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
            FROM TBL_STORE S
                     LEFT JOIN (
                SELECT STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH,
                       STORE_FILE_UUID, STORE_FILE_NAME, STORE_NUMBER,
                       RANK() OVER (PARTITION BY STORE_NUMBER ORDER BY STORE_FILE_NUMBER) AS RK
                FROM TBL_STORE_FILE
            ) F ON S.STORE_NUMBER = F.STORE_NUMBER AND F.RK = 1
        ) J ON B.STORE_NUMBER = J.STORE_NUMBER
        WHERE U.USER_NUMBER = #{userNumber}
        ORDER BY BASKET_NUMBER DESC
    </select>

    <!-- 장바구니에 상품 추가하기 -->
    <insert id="insert">
        <selectKey keyProperty="basketNumber" order="BEFORE" resultType="long">
            SELECT SEQ_BASKET.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO TBL_BASKET(BASKET_NUMBER, BASKET_CNT, STORE_NUMBER, USER_NUMBER)
        VALUES(#{basketNumber}, #{basketCnt}, #{storeNumber}, #{userNumber})
    </insert>

    <!-- 장바구니에 담긴 상품 개수 변경하기 -->
    <update id="update">
        UPDATE TBL_BASKET
        SET BASKET_CNT = #{basketCnt}
        WHERE STORE_NUMBER = #{storeNumber} AND USER_NUMBER = #{userNumber}
    </update>

    <!-- 장바구니에 담은 상품 삭제하기 -->
    <delete id="delete">
        DELETE FROM TBL_BASKET
        WHERE BASKET_NUMBER = #{basketNumber}
    </delete>

    <!-- 30일이 지나면 장바구니에 담긴 상품 자동으로 삭제하기 -->
    <delete id="deleteAfter30">
        DELETE FROM TBL_BASKET
        <![CDATA[WHERE BASKET_ADD_DATE < (SYSDATE - 30)]]>
    </delete>

    <!-- 장바구니에 담긴 상품 개수 -->
    <select id="count" resultType="_int">
        SELECT COUNT(BASKET_NUMBER)
        FROM TBL_BASKET
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <!-- 결제하기 직전 제품 개수 업데이트하기 -->
    <update id="updateCount">
        UPDATE TBL_BASKET
        SET BASKET_CNT = #{basketCnt}
        WHERE BASKET_NUMBER = #{basketNumber}
    </update>

    <!-- 회원 정보 가져오기 -->
    <select id="selectUser" resultType="UserDto">
        SELECT USER_NAME, USER_PHONE_NUMBER, USER_POST_CODE, USER_ADDRESS,
               USER_ADDRESS_DETAIL, USER_REFERENCE
        FROM TBL_USER
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <!-- 장바구니에서 구매할 상품 조회하기 -->
    <select id="selectBuy" resultType="BasketVo">
        SELECT BASKET_NUMBER, BASKET_CNT, B.STORE_NUMBER, U.USER_NUMBER,
               STORE_TITLE, STORE_PRICE,
               STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
        FROM TBL_USER U
                 JOIN TBL_BASKET B ON U.USER_NUMBER = B.USER_NUMBER
                 LEFT JOIN (
            SELECT STORE_TITLE, STORE_PRICE, STORE_FILE_NUMBER, S.STORE_NUMBER,
                   STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
            FROM TBL_STORE S
                     LEFT JOIN (
                SELECT STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH,
                       STORE_FILE_UUID, STORE_FILE_NAME, STORE_NUMBER,
                       RANK() OVER (PARTITION BY STORE_NUMBER ORDER BY STORE_FILE_NUMBER) AS RK
                FROM TBL_STORE_FILE
            ) F ON S.STORE_NUMBER = F.STORE_NUMBER AND F.RK = 1
        ) J ON B.STORE_NUMBER = J.STORE_NUMBER
        WHERE BASKET_NUMBER = #{basketNumber}
        ORDER BY BASKET_NUMBER DESC
    </select>

</mapper>
````

</div>
</details>

<details>
  <summary>myBasket.js</summary>
  <div markdown="">

````javascript
$(document).ready(function() {
  mainBasket1();
});

// 장바구니 리스트 실행
function mainBasket1() {
  let basket = '';
  $.ajax({
    url: '/myBasket/list',
    type: 'GET',
    success: function(obj){
      basket = getBigBox(obj);
      $('.big-box').html(basket);
      checkBoxBtn();

      // 삭제 버튼 실행
      $('.cancel-btn').on('click', function(){
        deleteProduct();
      })

      // 구매하기로 이동
      $('.buy-btn').on('click', function (){
        let checkedCount = $('.check-label2:checked').length;
        let basketList = [];
        let basketNumber = $('.check-label2:checked');


        basketNumber.each(function(index, element){
          let basketCnt = $(element).closest('.basket-content').find('.number-box').prop('value');
          let basketVoTemp = {
            basketNumber: $(element).val(),
            basketCnt: basketCnt
          };
          basketList.push(basketVoTemp);
        });

        let basketNumbers = [];
        basketNumber.each(function(){
          basketNumbers.push($(this).val());
        });

        if (checkedCount > 0) {
          // 체크박스가 선택되었을 경우 구매 페이지로 이동
          $.ajax({
            url: '/myBasket/modifyCount',
            type: 'patch',
            traditional : true,
            data: JSON.stringify(basketList),
            contentType: "application/json;charset=utf-8",
            success: function(){
              $.ajax({
                url: '/stores/buy',
                type: 'post',
                traditional: true,
                data: JSON.stringify(basketNumbers),
                contentType: "application/json;charset=utf-8",
                success: function() {
                  window.location.href = '/store/buy';
                }
              });
            }
          });
        } else {
          // 체크박스가 선택되지 않았을 경우 알림 표시
          alert('구매할 상품을 선택해주세요.');
        }
      })
    }
  });
}

// 장바구니에서 상품 삭제
function deleteProduct(){
  let checkNumber = $('.check-label2:checked');
  let basketNumbers = [];
  checkNumber.each(function(){
    basketNumbers.push($(this).val());
  });

  $.ajax({
    url: '/myBasket/remove',
    type: 'DELETE',
    traditional : true,
    contentType : "application/json;charset=utf-8",
    data : JSON.stringify(basketNumbers),
    success: function(){
      console.log(basketNumbers);
      checkNumber.each(function(){
        $(this).closest('.basket-content').remove();
      });
      location.reload();
    }
  });
}

// 구매내역 리스트 실행
function mainBasket2(){
  let basket = '';
  $.ajax({
    url: '/stores/buyList',
    type: 'GET',
    success: function(data) {
      basket = getBigBox2(data);
      $('.big-box').html(basket);
      createDatePicker();
    }
  });
};

$("#my-basket-btn").on("click", mainBasket1);
$("#my-pay-btn").on("click", mainBasket2);


function getBigBox(obj) {
  let text = '';

  text += `
      <table class="product-tbl">
          <thead>
              <tr>
                  <th class="check-img-box">
                      <input type="checkbox" id="check-label" class="check-img-input" />
                      <label for="check-label" class="check-img-label"> </label>
                  </th>
                  <th>상품정보</th>
                  <th>수량</th>
                  <th>가격</th>
                  <th>총 상품 금액</th>
              </tr>
          </thead>
          <tbody>
  `;

  if (obj.length === 0) {
    text += `
    <tr>
      <td colspan="5">장바구니에 담은 상품이 없습니다.</td>
    </tr>
  `;
  } else {
    for (let i = 0; i < obj.length; i++) {
      let priceAll = obj[i].basketCnt * obj[i].storePrice;
      var src = "/upload/" + obj[i].storeFileUploadPath + "/th_" + obj[i].storeFileUuid + "_" + obj[i].storeFileName;
      text += `
      <tr class="basket-content">
        <td class="check-img-box2">
            <input type="checkbox" id="check-label${i}" class="check-img-input check-label2" value="${obj[i].basketNumber}"/>
            <label for="check-label${i}" class="check-img-label"></label>
        </td>
        <td>
            <img src=${src} alt="상품">
            <p class="test-product">${obj[i].storeTitle}</p>
        </td>
        <td class="test-count">
            <div class="quantity-cnt-box">
                <button class="minus-box">-</button>
                <input class="number-box" type="text" value="${obj[i].basketCnt}" readonly />
                <button class="plus-box">+</button>
            </div>
        </td>
        <td class="test-price">${obj[i].storePrice}</td>
        <td class="test-result">${priceAll}</td>
    </tr>
    `;
    }
  }

  text += `
            </tbody>
      </table>
      <div class="btn-box">
        <button class="cancel-btn">삭제하기</button>
        <button class="buy-btn">구매하기</button>
      </div>
      <p class="buy-text">
          *장바구니 제품은 30일간 보관됩니다.
      </p>
      <p class="buy-text">
          *더 오래 보관하려면 [좋아요]로 등록하세요.
      </p>
      <p class="buy-text">
          *장바구니 제품은 품절되면 자동으로 목록에서 삭제됩니다.
      </p><p class="buy-text">
          *5만원 이상 구매 시 배송비는 무료입니다.
      </p>
  `;

  return text;
}

// 체크박스
function checkBoxBtn(){
  $("#check-label").click(function () {
    var chk = $(this).is(":checked");

    if (chk) {
      $(".check-img-input").prop("checked", true);
    } else {
      $(".check-img-input").prop("checked", false);
    }
  });
}

$(".product-list").on("change", ".check-img-input", function (e) {
  let target = e.target;
  if (!$(target).is(":checked")) {
    $("#check-label").prop("checked", false);
  }
});
````

</div>
</details>

### 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/37d94558-8b45-4202-943c-a3d0e5d19fd5">
</p>

</div>
</details>

***
## ✔️ MyPage(구매 내역)
* 데이트키퍼를 활용한 구매 기간 조회
* 카테고리별 드롭다운 기능
* 관리자 페이지에서 진행 상황을 바꿔주면 구매내역에서도 바뀐다 ex)배송중, 배송완료 등
* 구매내역 리스트 페이징 처리
## 💻 code
<details>
  <summary>BuyRestController.java</summary>
  <div markdown="">

````java
@RestController
@RequestMapping("/stores/*")
@RequiredArgsConstructor
public class BuyRestController {
    private final BuyService buyService;


    @GetMapping("/buyFilter")
    public List<BuyVo> buyFilterList(HttpServletRequest req, Long deliveryNumber){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        List<BuyVo> buyFilterList;

        if(deliveryNumber == 0){
            buyFilterList = buyService.findBuyOk(userNumber);
        }else{
            buyFilterList = buyService.FilterBuyOk(userNumber, deliveryNumber);
        }

        System.out.println("@@@" + buyFilterList.toString());
        return buyFilterList;
    }

    // 구매가 완료되면 제거하기
    @DeleteMapping("/remove")
    public void remove(@RequestBody Long[] basketNumbers){
        for(Long basketNumber : basketNumbers){
            buyService.remove(basketNumber);
        }
    }
}
````

</div>
</details>

<details>
  <summary>BuyService.java</summary>
  <div markdown="">

````java
@Service
@RequiredArgsConstructor
@Transactional
public class BuyService {
    private final BuyMapper buyMapper;

    // 회원 정보 조회하기
    @Transactional(readOnly = true)
    public UserDto findUser(Long userNumber){
        if(userNumber == null){
            throw new IllegalArgumentException("회원 번호가 없습니다.");
        }
        return Optional.ofNullable(buyMapper.selectUser(userNumber))
                .orElseThrow(()->{throw new IllegalArgumentException("존재하지 않는 회원 정보입니다.");});
    }

    // 장바구니에서 선택한 상품 가져오기
    @Transactional(readOnly = true)
    public BasketVo findBuy(Long basketNumber) {
        if (basketNumber == null) {
            throw new IllegalArgumentException("선택된 장바구니가 없습니다.");
        }
        return Optional.ofNullable(buyMapper.selectBuy(basketNumber))
                .orElseThrow(() -> {
                    throw new IllegalArgumentException("존재하지 않는 장바구니 정보입니다.");});
    }

    // 구매 정보 추가하기
    public void register(BuyDto buyDto){
        if(buyDto == null){
            throw new IllegalArgumentException("구매 상품 정보가 없습니다.");
        }
        buyMapper.insert(buyDto);
    }

    // 구매가 완료되면 장바구니에서 삭제하기
    public void remove(Long basketNumber){
        if(basketNumber == null){
            throw new IllegalArgumentException("장바구니 번호가 없습니다.");
        }
        buyMapper.delete(basketNumber);
    }

    // 구매 내역 조회하기
    @Transactional(readOnly = true)
    public List<BuyVo> findBuyOk(Long userNumber){
        if(userNumber == null){
            throw new IllegalArgumentException("회원 번호가 존재하지 않습니다.");
        }
        return buyMapper.selectBuyOk(userNumber);
    }

    // 구매 내역 필터 처리하기
    @Transactional(readOnly = true)
    public List<BuyVo> FilterBuyOk(Long userNumber, Long deliveryNumber){
        if(userNumber == null || deliveryNumber == null){
            throw new IllegalArgumentException("회원 번호 혹은 주문한 상품에 대한 정보가 존재하지 않습니다.");
        }
        return buyMapper.selectBuyOkFilter(userNumber, deliveryNumber);
    }
}
````

</div>
</details>

<details>
  <summary>BuyMapper.java</summary>
  <div markdown="">

````java
@Mapper
public interface BuyMapper {
    // 회원 정보 가져오기
    public UserDto selectUser(Long userNumber);

    // 장바구니에서 선택한 정보 가져오기
    public BasketVo selectBuy(Long basketNumber);

    // 구매 정보 추가하기
    public void insert(BuyDto buyDto);

    // 구매 완료되면 장바구니 삭제하기
    public void delete(Long basketNumber);

    // 구매내역 조회하기
    public List<BuyVo> selectBuyOk(Long userNumber);

    // 구매내역 필터 처리하기
    public List<BuyVo> selectBuyOkFilter(Long userNumber, Long deliveryNumber);
}
````

</div>
</details>

<details>
  <summary>BuyMapper.xml</summary>
  <div markdown="">

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.store.BuyMapper">

    <!-- 회원 정보 가져오기 -->
    <select id="selectUser" resultType="UserDto">
        SELECT USER_NAME, USER_PHONE_NUMBER, USER_POST_CODE, USER_ADDRESS,
               USER_ADDRESS_DETAIL, USER_REFERENCE
        FROM TBL_USER
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <!-- 장바구니에서 구매할 상품 조회하기 -->
    <select id="selectBuy" resultType="BasketVo">
        SELECT BASKET_NUMBER, BASKET_CNT, B.STORE_NUMBER, U.USER_NUMBER,
               STORE_TITLE, STORE_PRICE,
               STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
        FROM TBL_USER U
                 JOIN TBL_BASKET B ON U.USER_NUMBER = B.USER_NUMBER
                 LEFT JOIN (
            SELECT STORE_TITLE, STORE_PRICE, STORE_FILE_NUMBER, S.STORE_NUMBER,
                   STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
            FROM TBL_STORE S
                     LEFT JOIN (
                SELECT STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH,
                       STORE_FILE_UUID, STORE_FILE_NAME, STORE_NUMBER,
                       RANK() OVER (PARTITION BY STORE_NUMBER ORDER BY STORE_FILE_NUMBER) AS RK
                FROM TBL_STORE_FILE
            ) F ON S.STORE_NUMBER = F.STORE_NUMBER AND F.RK = 1
        ) J ON B.STORE_NUMBER = J.STORE_NUMBER
        WHERE BASKET_NUMBER = #{basketNumber}
        ORDER BY BASKET_NUMBER DESC
    </select>

    <!-- 구매 정보 추가하기 -->
    <insert id="insert">
        <selectKey keyProperty="buyNumber" order="BEFORE" resultType="long">
            SELECT SEQ_BUY.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO TBL_BUY(BUY_NUMBER, BUY_NAME, BUY_PHONE_NUMBER, BUY_ADDRESS,
                            BUY_ADDRESS_DETAIL, BUY_POST_CODE, BUY_REFERENCE, BUY_CNT, BUY_MSG,
                            USER_NUMBER, STORE_NUMBER, DELIVERY_NUMBER)
        VALUES(#{buyNumber}, #{buyName}, #{buyPhoneNumber}, #{buyAddress}, #{buyAddressDetail},
        #{buyPostCode}, #{buyReference}, #{buyCnt}, #{buyMsg}, #{userNumber}, #{storeNumber}, #{deliveryNumber})
    </insert>

    <!-- 구매가 완료된 장바구니에 담은 상품 삭제하기 -->
    <delete id="delete">
        DELETE FROM TBL_BASKET
        WHERE BASKET_NUMBER = #{basketNumber}
    </delete>

    <!-- 구매내역 조회하기 -->
    <select id="selectBuyOk" resultType="BuyVo">
        SELECT BUY_NUMBER, U.USER_NUMBER, J.STORE_NUMBER, TO_CHAR(BUY_DATE, 'YY-MM-DD') AS BUY_DATE_FORMAT,
               BUY_CNT, BUY_MSG, (BUY_CNT * J.STORE_PRICE) AS STORE_REAL_PRICE, STORE_TITLE,
               STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME,
               D.DELIVERY_NAME, D.DELIVERY_NUMBER, STORE_PRICE
        FROM TBL_USER U
                 JOIN TBL_BUY B ON U.USER_NUMBER = B.USER_NUMBER
                 LEFT JOIN (
            SELECT STORE_TITLE, STORE_PRICE, STORE_FILE_NUMBER, S.STORE_NUMBER,
                   STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
            FROM TBL_STORE S
                     LEFT JOIN (
                SELECT STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH,
                       STORE_FILE_UUID, STORE_FILE_NAME, STORE_NUMBER,
                       RANK() OVER (PARTITION BY STORE_NUMBER ORDER BY STORE_FILE_NUMBER) AS RK
                FROM TBL_STORE_FILE
            ) F ON S.STORE_NUMBER = F.STORE_NUMBER AND F.RK = 1
        ) J ON B.STORE_NUMBER = J.STORE_NUMBER
                 LEFT JOIN TBL_DELIVERY D ON B.DELIVERY_NUMBER = D.DELIVERY_NUMBER
        WHERE U.USER_NUMBER = #{userNumber}
        ORDER BY BUY_NUMBER DESC
    </select>

    <!-- 구매내역 필터 처리하기 -->
    <select id="selectBuyOkFilter" resultType="BuyVo">
        SELECT BUY_NUMBER, U.USER_NUMBER, J.STORE_NUMBER, TO_CHAR(BUY_DATE, 'YY-MM-DD') AS BUY_DATE_FORMAT,
               BUY_CNT, BUY_MSG, (BUY_CNT * J.STORE_PRICE) AS STORE_REAL_PRICE, STORE_TITLE,
               STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME,
               D.DELIVERY_NAME, D.DELIVERY_NUMBER, STORE_PRICE
        FROM TBL_USER U
                 JOIN TBL_BUY B ON U.USER_NUMBER = B.USER_NUMBER
                 LEFT JOIN (
            SELECT STORE_TITLE, STORE_PRICE, STORE_FILE_NUMBER, S.STORE_NUMBER,
                   STORE_FILE_UPLOAD_PATH, STORE_FILE_UUID, STORE_FILE_NAME
            FROM TBL_STORE S
                     LEFT JOIN (
                SELECT STORE_FILE_NUMBER, STORE_FILE_UPLOAD_PATH,
                       STORE_FILE_UUID, STORE_FILE_NAME, STORE_NUMBER,
                       RANK() OVER (PARTITION BY STORE_NUMBER ORDER BY STORE_FILE_NUMBER) AS RK
                FROM TBL_STORE_FILE
            ) F ON S.STORE_NUMBER = F.STORE_NUMBER AND F.RK = 1
        ) J ON B.STORE_NUMBER = J.STORE_NUMBER
                 LEFT JOIN TBL_DELIVERY D ON B.DELIVERY_NUMBER = D.DELIVERY_NUMBER
        WHERE U.USER_NUMBER = #{userNumber} AND D.DELIVERY_NUMBER = #{deliveryNumber}
        ORDER BY BUY_NUMBER DESC
    </select>

</mapper>
````

</div>
</details>

<details>
  <summary>myBasket.js</summary>
  <div markdown="">

````javascript
function getBigBox2(data) {
  let text = '';

  text += `
    <div class="find-purchase-history">
      <div class="double">
        <input id="datepicker1" type="text" name="test" autocomplete='off'/> ~
        <input id="datepicker2" type="text" name="test2" autocomplete='off'/>
      </div>
      <button class="check-btn" type="submit">조회</button>
    </div>
      
    <div class="dropdown-buy">
      <button class="dropdown-btn">
        전체
        <span class="material-symbols-rounded">
          expand_more
        </span>
      </button>
      <ul class="dropdown-menu">
        <li class="dropdown-item" data-status="0">전체</li>
        <li class="dropdown-item" data-status="1">결제완료</li>
        <li class="dropdown-item" data-status="2">상품준비중</li>
        <li class="dropdown-item" data-status="3">배송중</li>
        <li class="dropdown-item" data-status="4">배송완료</li>
      </ul>
    </div>
    <table class="buy-tbl">
      <thead>
        <tr>
          <th>주문날짜</th>
          <th>상품정보</th>
          <th>수량</th>
          <th>총 상품 금액</th>
          <th>진행상황</th>
        </tr>
      </thead>`;

  if (data.length === 0) {
    text += `
      <tbody>
        <tr>
          <td colspan="5">구매한 상품이 없습니다.</td>
        </tr>
      </tbody>`;
  } else {
    text += `<tbody>`;
    for (let i = 0; i < data.length; i++) {
    let priceAll = data[i].buyCnt * data[i].storePrice;
    var src = "/upload/" + data[i].storeFileUploadPath + "/th_" + data[i].storeFileUuid + "_" + data[i].storeFileName;
      text += `
        <tr>
          <td>${data[i].buyDateFormat}</td>
          <td>
            <img src=${src} alt="상품">
            <p class="test-product">${data[i].storeTitle}</p>
          </td>
          <td>${data[i].buyCnt}</td>
          <td>${priceAll}</td>
          <td>${data[i].deliveryName}</td>
        </tr>`;
    }
    text += `</tbody>`;
  }

  text += `
    </table>
    <div class="coopang-box">
      <img src="/img/coopang.png" alt="" class="coopang-img" />
    </div>`;

  return text;
}

// 달력
function createDatePicker() {
  //input을 datepicker로 선언
  $("#datepicker1, #datepicker2").datepicker({
    dateFormat: "yy-mm-dd", //달력 날짜 형태
    showOtherMonths: true, //빈 공간에 현재월의 앞뒤월의 날짜를 표시
    showMonthAfterYear: true, // 월- 년 순서가아닌 년도 - 월 순서
    changeYear: true, //option값 년 선택 가능
    changeMonth: true, //option값  월 선택 가능
    showOn: "both", //button:버튼을 표시하고,버튼을 눌러야만 달력 표시 ^ both:버튼을 표시하고,버튼을 누르거나 input을 클릭하면 달력 표시
    buttonImage:
      "http://jqueryui.com/resources/demos/datepicker/images/calendar.gif", //버튼 이미지 경로
    buttonImageOnly: true, //버튼 이미지만 깔끔하게 보이게함
    buttonText: "선택", //버튼 호버 텍스트
    yearSuffix: "년", //달력의 년도 부분 뒤 텍스트
    monthNamesShort: [
      "1월",
      "2월",
      "3월",
      "4월",
      "5월",
      "6월",
      "7월",
      "8월",
      "9월",
      "10월",
      "11월",
      "12월",
    ], //달력의 월 부분 텍스트
    monthNames: [
      "1월",
      "2월",
      "3월",
      "4월",
      "5월",
      "6월",
      "7월",
      "8월",
      "9월",
      "10월",
      "11월",
      "12월",
    ], //달력의 월 부분 Tooltip
    dayNamesMin: ["일", "월", "화", "수", "목", "금", "토"], //달력의 요일 텍스트
    dayNames: [
      "일요일",
      "월요일",
      "화요일",
      "수요일",
      "목요일",
      "금요일",
      "토요일",
    ], //달력의 요일 Tooltip
    minDate: "-5Y", //최소 선택일자(-1D:하루전, -1M:한달전, -1Y:일년전)
    maxDate: "+5y", //최대 선택일자(+1D:하루후, -1M:한달후, -1Y:일년후)
  });

  //초기값을 오늘 날짜로 설정해줘야 합니다.
  $("#datepicker").datepicker("setDate", "today"); //(-1D:하루전, -1M:한달전, -1Y:일년전), (+1D:하루후, -1M:한달후, -1Y:일년후)
}

// 장바구니, 주문완료 탭 변경
$(document).on("click", "#my-basket-btn", function() {
  $(this).find(".active-banner").addClass("selected");
  $("#my-pay-btn").find(".active-banner").removeClass("selected");
});

$(document).on("click", "#my-pay-btn", function() {
  $(this).find(".active-banner").addClass("selected");
  $("#my-basket-btn").find(".active-banner").removeClass("selected");
});

// 수량 처리
$(document).on("click", ".minus-box", function() {
  console.log("내려간다!!!!");
  let quantityInput = $(this).siblings(".number-box");
  let currentValue = parseInt(quantityInput.val());
  if (currentValue > 1) {
    currentValue--;
    quantityInput.val(currentValue);
    calculatePriceAll($(this));
  }
});

$(document).on("click", ".plus-box", function() {
  console.log("올라간다!!!!");
  let quantityInput = $(this).siblings(".number-box");
  let currentValue = parseInt(quantityInput.val());
  currentValue++;
  quantityInput.val(currentValue);
  calculatePriceAll($(this));
});

function calculatePriceAll(element) {
  let quantityInput = element.siblings(".number-box");
  let priceElement = element.closest(".basket-content").find(".test-price");
  let resultElement = element.closest(".basket-content").find(".test-result");

  let basketCnt = parseInt(quantityInput.val());
  let storePrice = parseFloat(priceElement.text());
  let priceAll = basketCnt * storePrice;
  resultElement.text(priceAll);
}

// 드롭다운 박스
$(document).ready(function() {
  $(document).on("click", ".dropdown-buy", function() {
    $(this).find('.dropdown-menu').toggle();
  });

  $(document).on("click", function(e) {
    var target = e.target;
    if (!$(target).is('.dropdown-buy') && !$(target).parents().is('.dropdown-buy')) {
      $('.dropdown-menu').hide();
    }
  });
});

$(document).on("click", ".dropdown-menu li", function() {
  var selectedItem = $(this).text();
  $('.dropdown-btn').html(selectedItem + `
        <span class="material-symbols-rounded">
          expand_more
        </span>
     `);
});
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/2c62f240-7902-4c19-a91b-a603b6de91c8">
</p>

</div>
</details>
