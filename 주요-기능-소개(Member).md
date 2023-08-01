# 📌 Member
## ✔️ 회원 가입
* ID를 Pk로 설정하여 중복 가입을 막기 위해 Ajax를 사용하여 사용자가 ID입력 후 중복검사 버튼을 눌렀을 때 가입된 아이디인지 
아닌지 Text를 뿌려줌
* 주소 API를 연동하여 사용자의 주소를 입력할 수 있게 해줌
* 닉네임이 중복되는 것을 막기위해 닉네임을 입력후 박스에서 벗어났을 때 중복된 닉네임인지 아닌지 Text를 뿌려줌 
* 이메일을 입력할 때 직접 입력과 드롭다운에 등록되어 있는 이메일 주소들을 선택하여 작성하게 함

## 💻 code
<details>
  <summary>UserController.java</summary>
  <div markdown="">

````java
@Controller
@RequestMapping("/user/*")
@RequiredArgsConstructor
public class UserController {

  private final UserService userService;

  @GetMapping("/join")
  public void join(){}

  @PostMapping("/join")
  public RedirectView join(UserDto userDto){
      userService.register(userDto);
      System.out.println(userDto);
      return new RedirectView("/user/login");
  }
}
````

</div>
</details>

<details>
  <summary>UserRestController.java</summary>
  <div markdown="">

````java
@RestController
@RequiredArgsConstructor
@RequestMapping("/users/*")
@Slf4j
public class UserRestController {
   private final UserService userService;
   @GetMapping("/checkId")
   public int checkUserId(String userId){
      return userService.checkUserId(userId);
   }

   @GetMapping("/checkNickname")
   public int checkUserNickname(String userNickname){
      return userService.checkUserNickname(userNickname);
   }
}
````

</div>
</details>

<details>
  <summary>UserService.java<summary>
  <div markdown="">

````java
@Service
@RequiredArgsConstructor
@Transactional
public class UserService {

    private final UserMapper userMapper;

    //    회원등록
    public void register(UserDto userDto){
        if(userDto == null){
            throw new IllegalArgumentException("회원정보 누락!!!");
        }

        userMapper.join(userDto);
    }

    @Transactional(readOnly = true)
    public int checkUserId(String userId){
        if(userId == null){
            throw new IllegalArgumentException("아이디 누락");
        }
        return userMapper.checkId(userId);
    }

    @Transactional(readOnly = true)
    public int checkUserNickname(String userNickname){
        if(userNickname == null){
            throw new IllegalArgumentException("닉네임 누락");
        }
        return userMapper.checkNickname(userNickname);
    }
}
````

</div>
</details>

<details>
  <summary>UserMapper.java</summary>
  <div markdown="">
  
````java
@Mapper
public interface UserMapper {

//    회원가입
    public void join(UserDto userDto);

//    아이디 중복확인
    public int checkId(String userId);

//    닉네임 중복확인
    public int checkNickname(String userNickname);
````

</div>
</details>

<details>
  <summary>UserMapper.xml</summary>
  <div markdown="">

````java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.user.UserMapper">
<!--    회원가입-->
    <insert id="join">
        <selectKey keyProperty="userNumber" order="BEFORE" resultType="long">
            SELECT SEQ_USER.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO TBL_USER (USER_NUMBER, USER_ID, USER_PASSWORD, USER_PHONE_NUMBER, USER_ADDRESS, USER_ADDRESS_DETAIL,
                               USER_NICKNAME, USER_GENDER, USER_NAME, USER_EMAIL, USER_REFERENCE, USER_POST_CODE)
        VALUES (#{userNumber}, #{userId}, #{userPassword}, #{userPhoneNumber}, #{userAddress}, #{userAddressDetail},
                 #{userNickname}, #{userGender}, #{userName}, #{userEmail}, #{userReference}, #{userPostCode})
    </insert>

<!--아이디 중복검사 -->
    <select id="checkId" resultType="int">
        SELECT COUNT(*) FROM TBL_USER
        WHERE USER_ID = #{userID}
    </select>
<!--닉네임 중복검사-->
    <select id="checkNickname" resultType="int">
        SELECT COUNT(*) FROM TBL_USER
        WHERE USER_NICKNAME = #{userNickname}
    </select>

</mapper>
````

</div>
</details>