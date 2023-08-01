# 📌 Member
## ✔️ 회원 가입
* ID를 Pk로 설정하여 중복 가입을 막기 위해 Ajax를 사용하여 사용자가 ID입력 후 중복검사 버튼을 눌렀을 때 가입된 아이디인지 
아닌지 Text를 뿌려줌
* 주소 API를 연동하여 사용자의 주소를 입력할 수 있게 해줌
* 닉네임이 중복되는 것을 막기위해 닉네임을 입력후 박스에서 벗어났을 때 중복된 닉네임인지 아닌지 Text를 뿌려줌 
* 이메일을 입력할 때 직접 입력과 드롭다운에 등록되어 있는 이메일 주소들을 선택하여 작성하게 함
* 비밀번호 유효성 검사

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
  <summary>UserService.java</summary>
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
}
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

<details>
  <summary>join.js</summary>
  <div markdown="">

````javascript
// 성별 체크 css
$(".female-box").on("click", function () {
  $(".female-box").css("background-color", "#e0e0e0");
  $(".male-box").css("background-color", "#FFF");
});

$(".male-box").on("click", function () {
  $(".male-box").css("background-color", "#e0e0e0");
  $(".female-box").css("background-color", "#FFF");
});


// 드롭다운 박스
$(document).ready(function() {
    $('.dropdown').click(function() {
      $(this).find('.dropdown-menu').toggle();
    });
  
    $(document).click(function(e) {
      var target = e.target;
      if (!$(target).is('.dropdown') && !$(target).parents().is('.dropdown')) {
        $('.dropdown-menu').hide();
      }
    });
});

$('.dropdown-menu li').on('click', function(){
    let $input = $('.dropdown-btn');
    let text = $(this).text();
    $input.html(text + `
    <span class="material-symbols-rounded">
    expand_more
    </span>
    `);
  })


// 주소 api
function sample6_execDaumPostcode() {
  new daum.Postcode({
      oncomplete: function(data) {
          // 팝업에서 검색결과 항목을 클릭했을때 실행할 코드를 작성하는 부분.

          // 각 주소의 노출 규칙에 따라 주소를 조합한다.
          // 내려오는 변수가 값이 없는 경우엔 공백('')값을 가지므로, 이를 참고하여 분기 한다.
          var addr = ''; // 주소 변수
          var extraAddr = ''; // 참고항목 변수

          //사용자가 선택한 주소 타입에 따라 해당 주소 값을 가져온다.
          if (data.userSelectedType === 'R') { // 사용자가 도로명 주소를 선택했을 경우
              addr = data.roadAddress;
          } else { // 사용자가 지번 주소를 선택했을 경우(J)
              addr = data.jibunAddress;
          }

          // 사용자가 선택한 주소가 도로명 타입일때 참고항목을 조합한다.
          if(data.userSelectedType === 'R'){
              // 법정동명이 있을 경우 추가한다. (법정리는 제외)
              // 법정동의 경우 마지막 문자가 "동/로/가"로 끝난다.
              if(data.bname !== '' && /[동|로|가]$/g.test(data.bname)){
                  extraAddr += data.bname;
              }
              // 건물명이 있고, 공동주택일 경우 추가한다.
              if(data.buildingName !== '' && data.apartment === 'Y'){
                  extraAddr += (extraAddr !== '' ? ', ' + data.buildingName : data.buildingName);
              }
              // 표시할 참고항목이 있을 경우, 괄호까지 추가한 최종 문자열을 만든다.
              if(extraAddr !== ''){
                  extraAddr = ' (' + extraAddr + ')';
              }
              // 조합된 참고항목을 해당 필드에 넣는다.
              document.getElementById("sample6_extraAddress").value = extraAddr;
          
          } else {
              document.getElementById("sample6_extraAddress").value = '';
          }

          // 우편번호와 주소 정보를 해당 필드에 넣는다.
          document.getElementById('sample6_postcode').value = data.zonecode;
          document.getElementById("sample6_address").value = addr;
          // 커서를 상세주소 필드로 이동한다.
          document.getElementById("sample6_detailAddress").focus();
      }
  }).open();
}

// 아이디 중복검사
$(document).ready(function() {
    // 중복 검사 버튼 클릭 시 이벤트 처리
    $(".double-check").click(function() {
        var userId = $(".id-box").val();  // 입력된 사용자 아이디

        // Ajax 요청
        $.ajax({
            url: "/users/checkId",
            type: "GET",
            data: { userId: userId },
            success: function(result) {
                // 중복 여부에 따라 처리
                if (result == 0) {
                    $('.id-err-text2').css("display","inline-block");
                     $('.id-err-text').css("display", "none");
                } else {
                    $('.id-err-text').css("display","inline-block");
                    $('.id-err-text2').css("display", "none");
                }
            },
            error: function() {
                console.log("오류 발생");
            }
        });
    });
});


// 비밀번호 일치
let pw1;
let pw2;

// 비밀번호 정규식 (특수문자, 8글자 이상)
let regex;

$('.password-box').on('change', function(){
    pw1 = $(this).val();
    regex = /^(?=.*[A-Za-z])(?=.*\d)(?=.*[$@$!%*#?&])[A-Za-z\d$@$!%*#?&]{8,}$/;
    console.log(pw1);
    if(regex.test(pw1)){
        $('.pw-err-text').css("display","none");
    } else {
        $('.pw-err-text').css("display","inline-block");
    }
});

$('.repassword-box').on('change', function(){
    pw2 = $(this).val();
    console.log(pw2);
    if(pw1 == pw2){
        $('.pw-err-text2').css("display","inline-block");
        $('.pw-err-text1').css("display","none");
    }else {
        $('.pw-err-text1').css("display","inline-block");
        $('.pw-err-text2').css("display","none");
    }
});



// 닉네임 중복검사
$('.nickname-box').on('blur', function (){
    var userNickname = $(".nickname-box").val();

    $.ajax({
        url: "/users/checkNickname",
        type: "GET",
        data: { userNickname : userNickname },
        success: function(result) {
            // 중복 여부에 따라 처리
            if (result == 0) {
                $('.nickName-err-text2').css("display","inline-block");
                $('.nickName-err-text').css("display", "none");
            } else {
                $('.nickName-err-text').css("display","inline-block");
                $('.nickName-err-text2').css("display", "none");
            }
        },
        error: function() {
            console.log("오류 발생");
        }
    });
});


// 이메일 주소 연결
let emailReal;
let email2;
let result;

$('.email-box').on('change', function () {
        let email = $(this).val();
        console.log(email);

        email2 = email;
    });

$('.dropdown-menu li').on('click', function () {
        let text = $(this).text();
        if (text == '직접입력') {
            $('.realEmail').val(email2);
            console.log($('.realEmail').val());
            return;
        }else {
            emailReal = email2 + text;
            $('.realEmail').val(emailReal);
        }

    console.log($('.realEmail').val());
    });


// 회원가입 실패처리


// $(document).ready(function(){
//     if(pw1 != pw2){
//         return;
//     }
// });
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/58b7b19d-5e79-4da6-9f77-ce61c2e4a548">
</p>

</div>
</details>

***
## ✔️ MyPage(회원정보 수정)
* 로그인을 했을 때 수정이 가능하고, 로그인시 생성되는 Session정보를 토대로 회원 정보를 가져옴
* ID는 수정을 못하고 나머지 정보는 수정 가능 
* 주소 API 연동(회원 가입과 동일)
* 닉네임 중복검사(회원 가입과 동일)
* 비밀번호 유효성 검사(회원 가입과 동일)
* 비동기 처리 이벤트 위임 처리 
* 프로필 사진 파일 처리

## 💻 code
<details>
  <summary>MyPageController.java</summary>
  <div markdown="">

````java
@Controller
@RequestMapping("/user/*")
@RequiredArgsConstructor
public class MyPageController {

    private final UserService userService;

    @GetMapping("/myPageMain")
    public void myPageMain(){

    }

 @GetMapping("/myPage")
    public void myPage() {
    }


    @PostMapping("/myPage")
    public RedirectView userUpdate(HttpServletRequest req, UserDto userDto, @RequestParam("userFile") MultipartFile multipartFile) {
        HttpSession session = req.getSession();
        Long userNumber = (Long)session.getAttribute("userNumber");
        System.out.println(multipartFile.getOriginalFilename());

        userDto.setUserNumber(userNumber);

        userService.userUpdate(userDto, multipartFile);

        return new RedirectView("/user/myPage");
    }
}
````

</div>
</details>

<details>
  <summary>MypageRestController.java</summary>
  <div markdown="">

````java
@RestController
@RequiredArgsConstructor
@RequestMapping("/myPages/*")
public class MyPageRestController {
    private final UserService userService;

    @GetMapping("/userInfo")
    public UserVo getUserInfo(HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        return userService.updateSelect(userNumber);
    }

}
````

</div>
</details>

<details>
  <summary>UserFileController.java</summary>
  <div markdown="">

````java
@RestController
@RequestMapping("/userFile/*")
@RequiredArgsConstructor
public class UserFileController {
    private final UserFileService userFileService;
    @Value("${file.dir}")
    private String fileDir;

    @GetMapping("/profileImg")
    public UserFileDto imgList(Long userNUmber){return userFileService.findList(userNUmber);}

    @GetMapping("/display")
    public byte[] display(String fileName) throws IOException {
        System.out.println(fileName);
        return FileCopyUtils.copyToByteArray(new File(fileDir, fileName));
    }

    @GetMapping("/download")
    // HttpServletResponse 와 동일하게 ResponseEntity 객체는 응답을 나타내는 객체이다.
    // 스프링에서 지원하는 응답 객체이며 기존의 응답 객체보다 간편하게 설정할 수 있다는 장점이 있다.
    public ResponseEntity<Resource> download(String fileName) throws UnsupportedEncodingException {
        // Resource 객체는 자원을 나타내는 객체이다. -> 스프링에서 지원하는 타입
        // 우리는 파일이라는 리소스를 다운로드 처리하기 위해 사용하고 있으며,
        // File 객체 보다 많은 종류의 리소스를 다룰 수 있고 스프링과 호환성이 좋다.
        // Resource는 인터페이스 이므로 객체를 만들 때는 자식 클래스를 사용한다.

        // JSP에서 File 객체를 사용하여 다운로드를 구현 했던 것을 스프링에서 지원하는 Resource 객체로 구분한다.
        Resource resource = new FileSystemResource(fileDir + fileName);
        HttpHeaders headers = new HttpHeaders();
        String name = resource.getFilename();

        // uuid를 제거하고 다운 받도록 한다.
        // indexOf("타겟"): 타겟이 몇 번째 인덱스인지 반환해준다.
        // aaa_bbb : 3
        // subString(index) : 문자열에서 해당 인덱스 번호 까지만 잘라준다.
        name = name.substring(name.indexOf("_") + 1);
        headers.add("Content-Disposition", "attachment; fileName=" + URLEncoder.encode(name, "UTF-8"));

        return new ResponseEntity<>(resource, headers, HttpStatus.OK);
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

 //    회원정보 수정
    public void userUpdate(UserDto userDto, MultipartFile multipartFile){
        if(userDto.getUserNumber() == null){
            throw new IllegalArgumentException("회원번호 누락");
        }else if(userDto == null){
            throw new IllegalArgumentException("회원정보 누락");
        }

        userMapper.userUpdate(userDto);
        if(multipartFile == null || multipartFile.isEmpty()){return;}
        userFileService.remove(userDto.getUserNumber());
        try {
            userFileService.registerAndSaveFiles(multipartFile, userDto.getUserNumber());
        } catch (IOException e) {
            e.printStackTrace();
        }

    }

    //    회원정보 수정 확인
    public UserVo updateSelect(Long userNumber){
        if(userNumber == null){
            throw new IllegalArgumentException("회원번호 누락");
        }

        return userMapper.updateSelect(userNumber);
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

//    회원정보 수정
    public void userUpdate(UserDto userDto);

//    회원정보 수정 확인
    public UserVo updateSelect(Long userNumber);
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

<update id="userUpdate">
        UPDATE TBL_USER
        SET USER_PASSWORD = #{userPassword},
            USER_NAME = #{userName},
            USER_GENDER = #{userGender},
            USER_EMAIL = #{userEmail},
            USER_ADDRESS = #{userAddress},
            USER_PHONE_NUMBER = #{userPhoneNumber},
            USER_NICKNAME = #{userNickname},
            USER_ADDRESS_DETAIL = #{userAddressDetail},
            USER_REFERENCE = #{userReference},
            USER_POST_CODE = #{userPostCode}
        WHERE  USER_NUMBER = #{userNumber}
    </update>

    <select id="updateSelect" resultType="userVo">
        SELECT U.USER_NUMBER, USER_NAME, USER_NICKNAME, USER_GENDER, USER_PHONE_NUMBER, USER_EMAIL, USER_ADDRESS, USER_ADDRESS_DETAIL
             , USER_FILE_NAME, USER_FILE_UPLOAD_PATH, USER_FILE_UUID, USER_REFERENCE, USER_POST_CODE
        FROM TBL_USER U
        LEFT JOIN TBL_USER_FILE F
           ON U.USER_NUMBER = F.USER_NUMBER
        WHERE U.USER_NUMBER = #{userNumber}
    </select>

</mapper>
````

</div>
</details>

<details>
  <summary>myPage.js</summary>
  <div markdown="">

````javascript
function mainPage() {
    dropDown();
    userModify();
    checkNickname();
    box();
    getUser();
    // 성별 체크 css
    $(".main-join").on("click",".female-box", function () {
        $(".female-box").css("background-color", "#e0e0e0");
        $(".male-box").css("background-color", "#FFF");
    });

    $(".main-join").on("click",".male-box", function () {
        $(".male-box").css("background-color", "#e0e0e0");
        $(".female-box").css("background-color", "#FFF");
    });
  //   userUpdate();
}


mainPage();

$("#my-modify-btn").on("click", mainPage);

$("#my-tier-btn").on("click", function () {

    getTier();
    tierCheck();
});

$(".main-join").on("click", ".ok-btn", function () {
  console.log("click!!!!!!!");
});


function getUser(){
    $.ajax({
       url:"/myPages/userInfo",
       type: "GET",
       dataType: "json",
       success: function (result) {
           console.log(result);
           let infoModifyPage = getMainJoin(result);

           $(".main-join").html(infoModifyPage);

       }
    });
}
````

````javascript
function getMainJoin(users) {
  return `
<form class="signup-form" action="/user/myPage" method="post" enctype="multipart/form-data">
  <div class="input-box">
            <div class="my-profile">
              <div class="profile">프로필</div>
              <div class="profile-file">
               <ul class="file-wrap">
                <!-- 썸네일 처리 해야함 -->
                <li class="img-list" style="background-image: url('/userFile/display?fileName=${users.userFileUploadPath+'/th_'+users.userFileUuid + '_' + users.userFileName}')">
                  <input
                    type="file"
                    id="post-image"
                    name="userFile"
                    accept="image/*"
                  />
                </li>
              </ul>
              </div>
              </div>
            <div class="input-id">
              
            </div>
           <div class="input-password">
              <div class="password">비밀번호</div>
              <input
                type="password"
                class="password-box"
                name="userPassword"
                placeholder="영문 대소문자 및 숫자 중 2개 이상 조합, 8자리 이상"
                autocomplete="off"
                required
              />
            </div>
            <span class="pw-err-text"
              >특수문자 포함 영문 대소문자 및 숫자 중 2개 이상 조합, 8자리 이상
              작성해주세요.</span
            >
            <div class="input-repassword">
              <div class="repassword">비밀번호 확인</div>
              <input type="password" class="repassword-box" required autocomplete="off"/>
            </div>
            <span class="pw-err-text1">일치하지 않는 비밀번호 입니다.</span>
            <span class="pw-err-text2">일치하는 비밀번호 입니다.</span>
            <div class="input-name">
              <div class="name">이름</div>
              <input type="text" class="name-box" name="userName" value="${users.userName}" required autocomplete="off"/>
            </div>
            <div class="input-nickname">
              <div class="nickname">닉네임</div>
              <input type="text" class="nickname-box" name="userNickname" value="${users.userNickname}" required autocomplete="off"/>
            </div>
            <span class="nickName-err-text">중복된 닉네임 입니다.</span>
            <span class="nickName-err-text2">사용 가능한 닉네임 입니다.</span>
            <div class="input-gender">
              <div class="gender">성별</div>
              <label for="gender-f">
                <div type="button" class="female-box" ${users.userGender.trim() == 'F' ? 'style="background-color: #e0e0e0"' : ''}>여성</div>
              </label>
              <label for="gender-m">
                <div type="button" class="male-box check-background" ${users.userGender.trim() == 'M' ? 'style="background-color: #e0e0e0"' : ''}>남성</div>
              </label>
              <input type="radio" name="userGender" id="gender-f"  value="F" ${users.userGender.trim() == 'F' ? 'checked' : ''} />
              <input type="radio" name="userGender" id="gender-m" value="M" ${users.userGender.trim() == 'M' ? 'checked' : ''}/>
            </div>
            <div class="input-phone">
              <div class="phone">휴대전화 번호</div>
              <input type="text" class="phone-box" name="userPhoneNumber" value="${users.userPhoneNumber}" required autocomplete="off"/>
            </div>
            <div class="input-email">
              <div class="email">이메일</div>
              <input type="hidden" name="userEmail" class="realEmail" value="${users.userEmail}">
              <input type="text" class="email-box" value="${users.userEmail}" required autocomplete="off"/>

              <div class="dropdown">
                <button class="dropdown-btn" type="button">
                  직접입력
                  <span class="material-symbols-rounded">
                    expand_more
                </span>
                </button>
                <ul class="dropdown-menu">
                  <li>직접입력</li>
                  <li>@naver.com</li>
                  <li>@hanmail.net</li>
                  <li>@gmail.com</li>
                  <li>@nate.com</li>
                </ul>
              </div>
            </div>
            <div class="email-text">
              ※ 아이디 비밀번호 찾기에 활용 되므로 정확하게 입력해 주세요.
            </div>
            <div class="input-address">
              <div class="address">주소</div>
              <input
                type="text"
                id="sample6_postcode"
                placeholder="우편번호"
                value="${users.userPostCode}"
                name="userPostCode"
                readonly
                required
              />
              <button type="button" class="search-address" onclick="sample6_execDaumPostcode();">
                우편변호 검색
              </button>
            </div>
            <input
              type="text"
              id="sample6_address"
              placeholder="주소"
              name="userAddress"
              readonly
              value="${users.userAddress}"
            />
            <input type="text" placeholder="상세주소" value="${users.userAddressDetail}" name="userAddressDetail" autocomplete="off" id="sample6_detailAddress" />
            <input type="text" placeholder="참고항목" id="sample6_extraAddress" name="userReference" value="${users.userReference}" readonly />
            <button type="submit" class="ok-btn">정보수정</button>
          </div>
  </form>
  `;
}
````

````javascript
$(".main-join").on("change", "#post-image", function (event) {
  let $input = $("#post-image");
  let $imgList = $(".img-lists");
  let file = event.target.files[0]; // 파일 객체를 얻음
  console.log(file);
  console.log("aaaaaaaaaaaaaaa");
  appendImg(file);
});

function appendImg(file) {
  let $imgList = $(".img-list");
  let src = URL.createObjectURL(file);

  $imgList
    .css("background-image", `url(${src})`)
    .css("background-size", "contain")
    .data("name", `${file.name}`);

  $imgList.addClass("x-box");
}

// 드롭다운 박스
function dropDown() {
    $('.main-join').ready(function() {
        $('.main-join').on('click', '.dropdown', function() {
            $(this).find('.dropdown-menu').toggle();
        });

        $('.main-join').on('click', function(e) {
            var target = e.target;
            if (!$(target).is('.dropdown') && !$(target).parents().is('.dropdown')) {
                $('.dropdown-menu').hide();
            }
        });
    });

    $('.main-join').on('click', '.dropdown-menu li', function(){
        let $input = $('.dropdown-btn');
        let text = $(this).text();
        $input.html(text + `
    <span class="material-symbols-rounded">
    expand_more
    </span>
    `);
    });
}

// 이메일 주소 연결
    let emailReal;
    let email2;
    let result;

    $('.main-join').on('change','.email-box', function () {
        let email = $(this).val();
        console.log(email);

        email2 = email;
    });

    $('.main-join').on('click', '.dropdown-menu li', function () {
        let text = $(this).text();
        if (text == '직접입력') {
            $('.realEmail').val(email2);
            console.log($('.realEmail').val());
            return;
        } else {
            emailReal = email2 + text;
            $('.realEmail').val(emailReal);
        }

        console.log($('.realEmail').val());
    });
}

function box(){
$(".female-box").on("click", function () {
    $(".female-box").css("background-color", "#e0e0e0");
    $(".male-box").css("background-color", "#FFF");
});

$(".male-box").on("click", function () {
    $(".male-box").css("background-color", "#e0e0e0");
    $(".female-box").css("background-color", "#FFF");
});
}

// 닉네임 중복검사
function checkNickname() {
    $('.main-join').on('blur', '.nickname-box', function () {
        var userNickname = $(".nickname-box").val();

        $.ajax({
            url: "/users/checkNickname",
            type: "GET",
            data: {userNickname: userNickname},
            success: function (result) {
                // 중복 여부에 따라 처리
                if (result == 0) {
                    $('.nickName-err-text2').css("display", "inline-block");
                    $('.nickName-err-text').css("display", "none");
                } else {
                    $('.nickName-err-text').css("display", "inline-block");
                    $('.nickName-err-text2').css("display", "none");
                }
            },
            error: function () {
                console.log("오류 발생");
            }
        });
    });
}
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/4409b8c1-0d11-461a-823a-46780179a43d">
</p>

</div>
</details>

***
## ✔️ MyPage(등급신청)
* 로그인을 했을 때 신청이 가능하고, 로그인 시 생성되는 membershipNumber토대로 정보를 가져옴
* 자격증 등록 파일처리
* 신청하기 버튼 클릭시 DB에 저장되어 관리자 페이지에서 확인 후 보류 또는 등급 업데이트 가능
* 비동기 처리 이벤트 위임 처리

## 💻 code
<details>
  <summary>LevelController.java</summary>
  <div markdown="">

````java
@Controller
@RequestMapping("/level/*")
@RequiredArgsConstructor
public class LevelController {

    private final LevelService levelService;

//    등급 신청
    @GetMapping("tier")
    public void insertTier(){}

    @PostMapping("tier")
    public RedirectView insertTier(LevelDto levelDto, HttpServletRequest req, @RequestParam("levelFile")MultipartFile file) {
        HttpSession session = req.getSession();
        Long userNumber = (Long) session.getAttribute("userNumber");

        levelDto.setUserNumber(userNumber);


        levelService.insertTier(file, levelDto);
        System.out.println(levelDto);
        return new RedirectView("/user/myPage");
    }



}
````

</div>
</details>

<details>
  <summary>LevelRestController.java</summary>
  <div markdown="">

````java
@RestController
@RequestMapping("/levels/*")
@RequiredArgsConstructor
public class LevelRestController {

    private final LevelService levelService;

    @GetMapping("myTier")
    public LevelVo selectTier(HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        return levelService.selectTier(userNumber);
    }

}
````

</div>
</details>

<details>
  <summary>LevelFileController.java</summary>
  <div markdown="">

````java
@RestController
@RequestMapping("/levelFile/*")
@RequiredArgsConstructor
public class LevelFileController {
    private final LevelFileService levelFileService;
    @Value("${file.dir}")
    private String fileDir;

    @GetMapping("/tierImg")
    public LevelFileDto imgList(Long levelNumber){return levelFileService.findList(levelNumber);}

    @GetMapping("/display")
    public byte[] display(String fileName) throws IOException {
        System.out.println(fileName);
        return FileCopyUtils.copyToByteArray(new File(fileDir, fileName));
    }

    @GetMapping("/download")
    // HttpServletResponse 와 동일하게 ResponseEntity 객체는 응답을 나타내는 객체이다.
    // 스프링에서 지원하는 응답 객체이며 기존의 응답 객체보다 간편하게 설정할 수 있다는 장점이 있다.
    public ResponseEntity<Resource> download(String fileName) throws UnsupportedEncodingException {
        // Resource 객체는 자원을 나타내는 객체이다. -> 스프링에서 지원하는 타입
        // 우리는 파일이라는 리소스를 다운로드 처리하기 위해 사용하고 있으며,
        // File 객체 보다 많은 종류의 리소스를 다룰 수 있고 스프링과 호환성이 좋다.
        // Resource는 인터페이스 이므로 객체를 만들 때는 자식 클래스를 사용한다.

        // JSP에서 File 객체를 사용하여 다운로드를 구현 했던 것을 스프링에서 지원하는 Resource 객체로 구분한다.
        Resource resource = new FileSystemResource(fileDir + fileName);
        HttpHeaders headers = new HttpHeaders();
        String name = resource.getFilename();

        // uuid를 제거하고 다운 받도록 한다.
        // indexOf("타겟"): 타겟이 몇 번째 인덱스인지 반환해준다.
        // aaa_bbb : 3
        // subString(index) : 문자열에서 해당 인덱스 번호 까지만 잘라준다.
        name = name.substring(name.indexOf("_") + 1);
        headers.add("Content-Disposition", "attachment; fileName=" + URLEncoder.encode(name, "UTF-8"));

        return new ResponseEntity<>(resource, headers, HttpStatus.OK);
    }
}
````

</div>
</details>

<details>
  <summary>myPage.js</summary>
  <div markdown="">

````javascript
mainPage();

$("#my-modify-btn").on("click", mainPage);

$("#my-tier-btn").on("click", function () {

    getTier();
    tierCheck();
});

$(".main-join").on("click", ".ok-btn", function () {
  console.log("click!!!!!!!");
});

function getTier(){
    $.ajax({
       url: "/levels/myTier",
       type: "GET",
       dataType: "json",
       success: function (result){
           console.log(result);
           let myTierPage = getMainTier(result);

           $(".main-join").html(myTierPage);
       }
    });
}
````

````javascript
function getMainTier(tier) {
  return `
 <form class="tier-form" action="/level/tier" method="post" enctype="multipart/form-data">
 <div class="tier-input-box">
      <div class="certificate-img-box">
        <div class="certiflcate">자격증(면허증)</div>
        <div class="certiflcate-img">
        <ul class="file-wrap tier__file-wrap">
        <!-- 썸네일 처리 해야함 -->
        <input
          type="file"
          id="post-image2"
          name="levelFile"
          accept="image/*"
          multiple
        />
        <li class="img-lists" style="background-image: url('/levelFile/display?fileName=${tier.levelFileUploadPath+'/th_'+tier.levelFileUuid + '_' + tier.levelFileName}')"></li>
       
      </ul>
        </div>
      </div>
      <div class="now-tier-box">
        <div class="now-tier">현재등급</div>
        <div class="now-tier-status">${tier.membershipName}</div>
      </div>
      <div class="now-tier-box">
        <div class="tier">신청등급</div>
        <label for="normal">
          <div class="normal-tier">일반회원</div>
        </label>

        <label for="style">
          <div class="style-tier">스타일 전문가</div>
        </label>

        <label for="care">
          <div class="care-tier">케어 전문가</div>
        </label>

        <input type="radio" name="membershipNumber" id="normal" value="1" />
        <input type="radio" name="membershipNumber" id="style" value="2"/>
        <input type="radio" name="membershipNumber" id="care" value="3"/>
      </div>
      <div class="explanation-box">
        <div class="explanation">제목</div>
        <input
          type="text"
          class="explanation1"
          name="levelTitle"
          placeholder="글 제목을 입력해주세요"
        />
        <textarea type="text" name="levelContent" class="explanation2"></textarea>
      </div>
      <div class="app-btn">
        <button class="cancel" type="button">취소</button>
        <button class="application" type="submit">신청하기</button>
      </div>
    </div>
   </form>
  `;
}
````

````javascript
// 등급 파일처리

$(".main-join").on("change", "#post-image2", function (event) {
    let $input = $("#post-image2");
    let $imgList = $(".img-lists");
    let file = event.target.files[0]; // 파일 객체를 얻음
    console.log(file);
    console.log("aaaaaaaaaaaaaaa");
    appendImg(file);
});

function appendImg(file) {
    let $imgList = $(".img-list");
    let src = URL.createObjectURL(file);

    $imgList
        .css("background-image", `url(${src})`)
        .css("background-size", "contain")
        .data("name", `${file.name}`);

    $imgList.addClass("x-box");
}

// 등급 체크박스
function tierCheck() {
    $(".main-join").on("click",".normal-tier", function () {
        $(".normal-tier").css("background-color", "#e0e0e0");
        $(".style-tier").css("background-color", "#FFF");
        $(".care-tier").css("background-color", "#FFF");
    });

    $(".main-join").on("click", ".style-tier", function () {
        $(".style-tier").css("background-color", "#e0e0e0");
        $(".care-tier").css("background-color", "#FFF");
        $(".normal-tier").css("background-color", "#FFF");
    });

    $(".main-join").on("click", ".care-tier", function () {
        $(".care-tier").css("background-color", "#e0e0e0");
        $(".normal-tier").css("background-color", "#FFF");
        $(".style-tier").css("background-color", "#FFF");
    });
}
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/HairNada/assets/126428486/988415d9-df19-42e0-91a0-12e1efc7c281">
</p>

</div>
</details>