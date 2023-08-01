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
