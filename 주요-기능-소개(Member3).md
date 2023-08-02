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

<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/37d94558-8b45-4202-943c-a3d0e5d19fd5">
</p>

</div>
</details>