# 📌Login
## ✔로그인
 * 로그인 시 Ajax를 사용하여 비동기 방식으로 DB에 저장된 ID와 PW를 가져와<br>
사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
 * 로그인 성공 시 Session생성, MemberShipNumber생성 및 메인 페이지로 이동
 * 카카오 API를 사용한 로그인 처리
## 💻 code
<details>
  <summary>UserController.java</summary>
 <div markdown="">

````java
@Controller
@RequestMapping("/user/*")
@RequiredArgsConstructor
public class UserController { {

    private final UserService userService;

    // 로그인 화면
    @GetMapping("/login")
    public void login(){}
    
    // 로그인 처리
    @PostMapping("/login")
    public RedirectView login(String userId, String userPassword, HttpServletRequest req){
        try {
            Long userNumber = userService.findUserNumber(userId, userPassword).getUserNumber();
            Long membershipNumber = userService.findUserNumber(userId, userPassword).getMembershipNumber();
            // 로그인 성공시 세션에 담기
            req.getSession().setAttribute("userNumber" , userNumber);
            req.getSession().setAttribute("membershipNumber", membershipNumber);
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
            return new RedirectView("/user/login");
        }
        return new RedirectView("/");
    }

  }
  
````
</div>
</details>

<details>
  <summary>UserRestController.java</summary>
  <div markdwon="">

````java
@RestController
@RequiredArgsConstructor
@RequestMapping("/users/*")
@Slf4j
public class UserRestController {
   private final UserService userService;

 @PostMapping("/registerKakao")
   public ResponseEntity<String> registerKakaoUser(@RequestBody UserDto userDto, HttpServletRequest req) {
      System.out.println("@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@"+ userDto);
      try {
         // 중복된 ID인 경우 에러 응답 반환
         if (userService.checkUserId(userDto.getUserId()) > 0) {
            // 이미 사용 중인 ID일 경우 로그인 처리
            Long userNumber = userService.apiUserLogin(userDto.getUserId());
            req.getSession().setAttribute("userNumber", userNumber);
            return ResponseEntity.ok("Kakao login successful.");
         }

         // 카카오 사용자 정보를 UserService를 통해 처리
         userService.registerKakaoUser(userDto);
         req.getSession().setAttribute("userNumber", userDto.getUserNumber());

         // 사용자 정보 처리 후, 필요한 응답을 반환
         return ResponseEntity.ok("Kakao registration successful. Please log in.");
      } catch (Exception e) {
         return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("Failed to process Kakao login information.");
      }
   }

   @GetMapping("/logout")
   public RedirectView logout(HttpServletRequest request) {
      try {
         // 세션 초기화
         request.getSession().invalidate();

         // 클라이언트에서 카카오 API 정보 초기화를 위한 스크립트 실행
         String kakaoLogoutScript = "<script>\n" +
                 "    if (Kakao.isInitialized()) {\n" +
                 "        Kakao.Auth.logout(function () {\n" +
                 "            console.log('Kakao API 정보 초기화 완료');\n" +
                 "        });\n" +
                 "    }\n" +
                 "</script>";
         request.setAttribute("kakaoLogoutScript", kakaoLogoutScript);

         // 클라이언트에서 네이버 API 정보 초기화를 위한 스크립트 실행
         String naverLogoutScript = "<script>\n" +
                 "    var xhr = new XMLHttpRequest();\n" +
                 "    xhr.open('GET', 'https://nid.naver.com/nidlogin.logout');\n" +
                 "    xhr.onload = function () {\n" +
                 "        console.log('Naver API 정보 초기화 완료');\n" +
                 "    };\n" +
                 "    xhr.send();\n" +
                 "</script>";
         request.setAttribute("naverLogoutScript", naverLogoutScript);

         // 페이지 이동
         return new RedirectView("/user/myPage");
      } catch (Exception e) {
         // 오류 처리
         e.printStackTrace();
         // 오류 페이지로 이동하거나 다른 적절한 처리를 수행할 수 있습니다.
         return null;
      }
   }
}
}
````

</div>
</details>


<details>
  <summary>UserService.java</summary>
 <div markdown="">

````java
@Service
@RequiredArgsConstructor
@Transactional
public class UserService {
 
   private final UserMapper userMapper;

   /**
     * 회원조회
     * @param userId
     * @param userPassword
     * @return
     * @throws IllegalArgumentException 존재하지 않는 id, pw로 조회하는 경우
     */
    @Transactional(readOnly = true)
    public UserDto findUserNumber(String userId, String userPassword){
        if(userId == null || userPassword == null){
            throw new IllegalArgumentException("아이디 또는 패스워드 누락");
        }

        return Optional.ofNullable(userMapper.selectUserNumber(userId, userPassword))
                .orElseThrow(() -> {throw new IllegalArgumentException("존재하지 않는 회원입니다 !!");});
    }

//    로그인 api
    public Long apiUserLogin(String userId){
        if(userId == null){
            throw new IllegalArgumentException("회원 아이디 누락");
        }

        return userMapper.apiUserLogin(userId);
    }

//    로그인 api
public void registerKakaoUser(UserDto userDto) {
    if (userDto == null) {
        throw new IllegalArgumentException("카카오 회원 정보가 없습니다.");
    }

    // 중복된 ID인 경우 로그인 처리
    if (checkUserId(userDto.getUserId()) > 0) {

        apiUserLogin(userDto.getUserId());
        return;
    }

    // 받은 사용자 정보를 처리하는 로직을 구현
    System.out.println("Received Kakao user information:");
    System.out.println("Email: " + userDto.getUserEmail());
    System.out.println("ID: " + userDto.getUserId());
    System.out.println("Gender: " + userDto.getUserGender());
    System.out.println("Nickname: " + userDto.getUserName());

    // 사용자 정보 처리 후, 로직을 수행하거나 응답을 반환
    try {
        userMapper.insertKakao(userDto);
    } catch (Exception e) {
        throw new IllegalArgumentException("Failed to process Kakao login information.");
    }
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

   //    로그인
    public UserDto selectUserNumber(@Param("userId") String userId, @Param("userPassword") String userPassword);

}
````
</div>
</details>

<details>
  <summary>UserMapper.xml</summary>
 <div markdown="">

````xml

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.user.UserMapper">

<!-- 로그인용-->
    <select id="selectUserNumber" resultType="UserDto">
        SELECT USER_NUMBER, MEMBERSHIP_NUMBER FROM TBL_USER
        WHERE USER_ID = #{userId} AND USER_PASSWORD = #{userPassword}
    </select>

<!--api 로그인-->
    <select id="apiUserLogin" resultType="long">
        SELECT USER_NUMBER FROM TBL_USER
        WHERE USER_ID = #{userId}
    </select>


    <!--카카오 회원 등록-->
    <insert id="insertKakao">
        <selectKey keyProperty="userNumber" order="BEFORE" resultType="long">
            SELECT SEQ_USER.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO TBL_USER (USER_NUMBER, USER_ID, USER_NAME, USER_EMAIL, USER_GENDER)
        VALUES (#{userNumber}, #{userId}, #{userName}, #{userEmail}, #{userGender})
    </insert>

</mapper>
````
</div>
</details>


<details>
  <summary>login.js</summary>
 <div markdown="">

````jacascript
// 로그인 실패 alert로 했음 css실행은 왜 안될까..?
$(document).ready(function(){
$('.login-button').click(function (){
  var userId = $(".login-box").val();
  var userPassword = $(".password-box").val();

  $.ajax({
    url : "/users/loginFail",
    type: "GET",
    data: {
      userId : userId,
      userPassword : userPassword
    },
    success : function(result){
      if(result == 0){
        alert("로그인 또는 비밀번호가 일치하지 않습니다");
        // $('id-pw-no').css("display", "inline-block");
      }
    },
    error: function(){
      console.log("로그인 오류!!");
    }
  });
});
});

````

````javascript
Kakao.init("f8c795cb98118ca5b620945fd0409812"); //발급받은 키 중 javascript키를 사용해준다.
console.log(Kakao.isInitialized()); // sdk초기화여부판단
// 카카오로그인
function kakaoLogin() {
    Kakao.Auth.login({
        success: function (response) {
            Kakao.API.request({
                url: '/v2/user/me',
                success: function (userDto) {
                    console.log(userDto)
                    let userId = userDto.id
                    let userGender = userDto.kakao_account.gender == 'male' ? 'M' : 'F'; // 성별을 M 또는 F로 변환

                    const data = {
                        userId: userId,
                        userEmail: userDto.kakao_account.email,
                        userGender: userGender,
                        userName: userDto.properties.nickname
                    };
                    console.log(data);
                    // 서버로 userInfo 객체를 전송하는 로직을 구현
                    sendUserInfoToServer(data);
                    // 페이지 이동
                    window.location.href = "http://localhost:10000/";
                },
                fail: function (error) {
                    console.log(error);
                },
            });
        },
        fail: function (error) {
            console.log(error);
        },
    });
}

// 서버로 사용자 정보 전송
function sendUserInfoToServer(data) {
    const xhr = new XMLHttpRequest();
    xhr.open('POST', '/users/registerKakao');
    xhr.setRequestHeader('Content-Type', 'application/json');
    xhr.onload = function () {
        if (xhr.status === 200) {
            // 서버로부터 성공적인 응답을 받았을 때의 처리 로직
            console.log('User info sent successfully.');
        } else {
            // 서버로부터 실패 응답을 받았을 때의 처리 로직
            console.log('Failed to send user info.');
        }
    };
    xhr.send(JSON.stringify(data));
}

// 카카오로그아웃
function kakaoLogout() {
    if (Kakao.Auth.getAccessToken()) {
        Kakao.API.request({
            url: '/v1/user/unlink',
            success: function (response) {
                console.log(response);
                // 페이지 이동
                window.location.href = "http://localhost:10000/";
            },
            fail: function (error) {
                console.log(error);
            },
        });
        Kakao.Auth.setAccessToken(undefined);
    }
}



````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
 <div markdown="">

<p align="center">
  <img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/e2622840-60b0-4cbd-8afd-b094f6f37fdb">
</p>

</div>
</details>

***

## ✔계정찾기
  * 회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교하여 일치하면 작성한 이메일로 ID, PW가 전송된다.(SMTP Api사용)

## 💻 code
<details>
  <summary>UserController.java</summary>
 <div markdown="">

````java
@Controller
@RequestMapping("/user/*")
@RequiredArgsConstructor
public class UserController {

    private final EmailService emailService;

//  계정찾기
    @GetMapping("/find-id")
    public void find(){}

   @PostMapping("/find-id")
   public RedirectView sendMail(UserDto userDto){
       emailService.sendIdPasswordEmail(userDto);
       System.out.println("메일 전송 완료");
       return new RedirectView("/user/login");
   }

}
````
</div>
</details>

<details>
  <summary>EmailService.java</summary>
 <div markdown="">

````java
@Service
@RequiredArgsConstructor
public class EmailService {
//    private final JavaMailSender emailSender;
    private final UserMapper userMapper;

    @Value("${spring.mail.email}")
    private String emailSend;
    @Value("${spring.mail.password}")
    private String passwordSend;

    public void sendIdPasswordEmail(UserDto userDto) {
        UserDto findUserDto = userMapper.findUserIdPassword(userDto);

        String userEmail = findUserDto.getUserEmail();
        String userName = findUserDto.getUserName();
        String userId = findUserDto.getUserId();
        String userPassword = findUserDto.getUserPassword();

        System.out.println("@@@" + findUserDto);
        System.out.println("@@@" + findUserDto.getUserEmail());

        // 1. 발신자의 메일 계정과 비밀번호 설정
        final String senderEmail = emailSend;
        final String senderPassword = passwordSend;

        // 2. Property에 SMTP 서버 정보 설정
        Properties prop = new Properties();
        prop.put("mail.smtp.auth", true);
        prop.put("mail.smtp.starttls.enable", true);
        prop.put("mail.smtp.host", "smtp.gmail.com");
        prop.put("mail.smtp.port", 587);

        // 3. SMTP 서버 정보와 사용자 정보를 기반으로 Session 클래스의 인스턴스 생성
        Session session = Session.getInstance(prop, new javax.mail.Authenticator() {
            protected PasswordAuthentication getPasswordAuthentication() {
                return new PasswordAuthentication(senderEmail, senderPassword);
            }
        });

        // 4. Message 클래스의 객체를 사용하여 수신자와 내용, 제목의 메시지를 작성한다.
        // 5. Transport 클래스를 사용하여 작성한 메세지를 전달한다.

        MimeMessage message = new MimeMessage(session);
        try {
            message.setFrom(new InternetAddress(senderEmail));

            // 수신자 메일 주소
            message.addRecipient(Message.RecipientType.TO, new InternetAddress(userEmail));

            // Subject
            message.setSubject("HairNada에서 계정 정보를 알려드립니다.");

            // Text
            String emailContent = userName + "님의 아이디와 패스워드를 알려드립니다.\n\n";
            emailContent += "아이디: " + userId + "\n";
            emailContent += "패스워드: " + userPassword + "\n";
            message.setText(emailContent);

            Transport.send(message);    // send message
        } catch (AddressException e) {
            e.printStackTrace();
        } catch (MessagingException e) {
            e.printStackTrace();
        }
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
//    계정찾기 smtp-> api 사용하기
//    등급신청 할 때 맴버십 넘버 보내주기
    public UserDto findUserIdPassword(UserDto userDto);
}
````
</div>
</details>

<details>
  <summary>UserMapper.xml</summary>
 <div markdown="">

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.user.UserMapper">
<!--계정찾기 -->
    <select id="findUserIdPassword" resultType="UserDto">
        SELECT USER_NUMBER, USER_ID, USER_PASSWORD, USER_NAME, USER_EMAIL
        FROM TBL_USER
        WHERE USER_NAME = #{userName} AND USER_EMAIL = #{userEmail}
    </select>

</mapper>
````

</div>
</details>

<details>
  <summary>find-id.js</summary>
  <div markdown="">

````javascript
// Kakao.init("286502551dc04dfa252e2363dc526b97"); //발급받은 키 중 javascript키를 사용해준다.
console.log(Kakao.isInitialized()); // sdk초기화여부판단
//카카오로그인
function kakaoLogin() {
  Kakao.Auth.login({
    success: function (response) {
      Kakao.API.request({
        url: "/v2/user/me",
        success: function (response) {
          console.log(response);
        },
        fail: function (error) {
          console.log(error);
        },
      });
    },
    fail: function (error) {
      console.log(error);
    },
  });
}
//카카오로그아웃
function kakaoLogout() {
  if (Kakao.Auth.getAccessToken()) {
    Kakao.API.request({
      url: "/v1/user/unlink",
      success: function (response) {
        console.log(response);
      },
      fail: function (error) {
        console.log(error);
      },
    });
    Kakao.Auth.setAccessToken(undefined);
  }
}
// Kakao login Api

// Naver login Api

var naverLogin = new naver.LoginWithNaverId({
  clientId: "WrhFKCThICjKmn55AsTp", //내 애플리케이션 정보에 cliendId를 입력해줍니다.
  callbackUrl: "http://127.0.0.1:5500/hairnada/html/login.html", // 내 애플리케이션 API설정의 Callback URL 을 입력해줍니다.
  isPopup: false,
  callbackHandle: true,
});

naverLogin.init();

window.addEventListener("load", function () {
  naverLogin.getLoginStatus(function (status) {
    if (status) {
      var email = naverLogin.user.getEmail(); // 필수로 설정할것을 받아와 아래처럼 조건문을 줍니다.

      console.log(naverLogin.user);

      if (email == undefined || email == null) {
        alert("이메일은 필수정보입니다. 정보제공을 동의해주세요.");
        naverLogin.reprompt();
        return;
      }
    } else {
      console.log("callback 처리에 실패하였습니다.");
    }
  });
});

var testPopUp;
function openPopUp() {
  testPopUp = window.open(
    "https://nid.naver.com/nidlogin.logout",
    "_blank",
    "toolbar=yes,scrollbars=yes,resizable=yes,width=1,height=1"
  );
}
function closePopUp() {
  testPopUp.close();
}

function naverLogout() {
  openPopUp();
  setTimeout(function () {
    closePopUp();
  }, 1000);
}


// 계정찾기
$('.find-btn').click(function(){
  alert("메일 전송이 완료되었습니다. 메일함을 확인해주세요!");
});
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdwon="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/71efe436-7dcf-435a-bdf7-421ed5f86be5">

</p>

</div>
</details>

