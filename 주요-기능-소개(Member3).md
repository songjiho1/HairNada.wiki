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
