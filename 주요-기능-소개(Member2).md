# 📌 Member
## ✔️ MyPage(작성글)
* 로그인을 했을 때 수정이 가능하고, 로그인시 생성되는 Session의 회원 번호와 게시글의 회원 번호와 비교하여 내가 작성한 게시글 리스트를 뽑아온다.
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