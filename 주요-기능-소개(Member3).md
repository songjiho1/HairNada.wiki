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
  <summary>BasketService</summary>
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
