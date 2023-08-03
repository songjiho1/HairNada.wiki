# 📌 Test
## ✔️ 테스트 페이지
* 로그인을 했을 때 사용이 가능하고, 질문에 맞는 답변의 경우의 수를 계산하여 얼굴형이 나옴
* 결과 페이지에 얼굴형이 맞는 헤어스타일을 랜덤으로 추천해준다.
## 💻 code
<details>
  <summary>TestPageController.java</summary>
  <div markdown="">

````java
@Controller
@RequestMapping("/test/*")
@RequiredArgsConstructor
public class TestPageController {

    @GetMapping("/hairNadaTest")
    public String hairNadaTest(){
        return "hairnadatest/hairNadaTest";
    }

}
````

</div>
</details>

<details>
  <summary>TestRestController.java</summary>
  <div markdown="">

````java
@RestController
@RequiredArgsConstructor
@RequestMapping("/tests/*")
public class TestRestController {

    private final TestService testService;

    @GetMapping("/hairTest")
    public List<HairTestVo> hairTest(@RequestParam("resultList") List<Integer> resultList){
        List<HairTestVo> result = testService.testResult(resultList);


        System.out.println("~~~~~~~~~~~~~" + result);
        System.out.println("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~" + resultList);
        return result;
    }

}
````

</div>
</details>

<details>
  <summary>TestService.java</summary>
  <div markdown="">

````java
@Service
@RequiredArgsConstructor
public class TestService {

    private final HairTestMapper hairTestMapper;

    public List<HairTestVo> testResult(List<Integer> resultList){
//        int[] arr = new int[6];
//
//        int count = 0;
////        resultList.get(0) ==1
//
//        if(resultList.get(0) == 1){
//            count++;
//        }else if(resultList.get(1) == 1){
//            count++;
//        }

        int eggFace = 0;
        int longFace = 0;
        int roundFace = 0;
        int triangleFace = 0;
        int sixFace = 0;
        int squareFace = 0;

        if(resultList.get(1) == 1){
            eggFace++;
            longFace++;
            roundFace++;
        }else {
            triangleFace++;
            sixFace++;
            squareFace++;
        }
        if(resultList.get(2) == 1){
            eggFace++;
            roundFace++;
            sixFace++;
            squareFace++;
        }else {
            longFace++;
            triangleFace++;
        }
        if(resultList.get(3) == 1){
            eggFace++;
            roundFace++;
            longFace++;
            triangleFace++;
        }else {
            sixFace++;
            squareFace++;
        }
        if(resultList.get(4) == 0){
            sixFace++;
            triangleFace++;
        }else if(resultList.get(4) == 1){
            eggFace++;
            roundFace++;
        }else {
            longFace++;
            squareFace++;
        }
        if(resultList.get(5) == 1){
            triangleFace++;
            sixFace++;
            squareFace++;
        }else {
            eggFace++;
            roundFace++;
            longFace++;
        }


        int maxCount = Math.max(eggFace, Math.max(longFace, Math.max(roundFace, Math.max(triangleFace, Math.max(sixFace, squareFace)))));


        Long shapeNumber = 0L;
        if (maxCount == eggFace) {
            shapeNumber = 1L;
        } else if (maxCount == longFace) {
            shapeNumber = 2L;

        } else if (maxCount == roundFace) {
            shapeNumber = 3L;

        } else if (maxCount == triangleFace) {
            shapeNumber = 4L;

        } else if (maxCount == sixFace) {
            shapeNumber = 5L;

        } else {
            shapeNumber = 6L;
        }

        return hairTestMapper.selectTestResult(shapeNumber, resultList.get(0) == 0 ? "M" : "F");

    }
}
````

</div>
</details>

<details>
  <summary>HairTestMapper.java</summary>
  <div markdown="">

````java
@Mapper
public interface HairTestMapper {

    public List<HairTestVo> selectTestResult(@Param("shapeNumber")Long shapeNumber, @Param("hairGender")String hairGender);
}
````

</div>
</details>

<details>
  <summary>HairTestMapper.xml</summary>
  <div markdown="">

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.hairnada.mapper.hairTest.HairTestMapper">

    <select id="selectTestResult" resultType="hairTestVo">
        SELECT HAIR_NUMBER, HAIR_NAME, HAIR_GENDER, SHAPE_NUMBER,
               HAIR_FILE_NAME, HAIR_FILE_UPLOAD_PATH, HAIR_FILE_UUID, SHAPE_NAME
        FROM  (
                  SELECT ROWNUM, H.HAIR_NUMBER, H.HAIR_NAME, H.HAIR_GENDER, H.SHAPE_NUMBER,
                         HF.HAIR_FILE_NAME, HF.HAIR_FILE_UPLOAD_PATH, HF.HAIR_FILE_UUID,
                         FS.SHAPE_NAME
                  FROM (
                           SELECT HAIR_NUMBER, HAIR_NAME, HAIR_GENDER, SHAPE_NUMBER
                           FROM TBL_HAIR
                           WHERE SHAPE_NUMBER = #{shapeNumber} AND HAIR_GENDER = #{hairGender}
                       ) H
                           LEFT JOIN TBL_HAIR_FILE HF
                                     ON H.HAIR_NUMBER = HF.HAIR_NUMBER
                           JOIN TBL_FACE_SHAPE FS
                                ON H.SHAPE_NUMBER = FS.SHAPE_NUMBER
              )S1
    <![CDATA[
        WHERE ROWNUM <= 2
        ]]>

    </select>

</mapper>
````

</div>
</details>

<details>
  <summary>examplePage.js</summary>
  <div markdown="">

````javascript
// 모듈 설정 필수
import * as recommend from "/js/hairnadatest/recommendation.js";
import * as quiz from "/js/hairnadatest/quiz-recommendation.js";

// main페이지 설정 예시
recommend.setMainText(
    "헤어스타일 추천",
    "각 문항에 답변하시면 헤어 스타일을 추천합니다."
);

// rec-box에 main모듈 넣기
// main모듈이 main html을 반환함
$(".rec-box").html(recommend.main());

// 메인 페이지 btn스타일 변경 예시
recommend.setBtnStyle("#222", 20, "white", "none");
recommend.setMainTitleStyle(50, "#222");

//quiz 페이지 스타일 예시
quiz.setQuizBtnStyle("#222", 20, "white", "none");
quiz.setQuizMainTitleStyle(50, "#222");

//quiz페이지 만들기 예시
quiz.makeQuizPage(
    6,
    ["Q1", "Q2", "Q3", "Q4", "Q5", "Q6"],
    [
        "당신의 성별은?",
        "당신은 광대가 부각된 편입니까?",
        "당신의 얼굴 길이는?",
        "당신은 턱이 부각된 편입니까?",
        "당신이 듣는 첫인상은?",
        "당신은 어떤 각도의 얼굴도 자신 있습니까?",
    ],
    [
        ["남", "여"],
        ["그렇다.", "그렇지 않다.", "모르겠다."],
        ["긴 편이다.", "짧은 편이다."],
        ["그렇다.", "그렇지 않다.", "모르겠다."],
        ["차갑다.", "귀엽다.", "친근하다."],
        ["그렇다.", "그렇지 않다.", "모르겠다."],
    ]
);

// 사용자가 선택한 문항을 처리하도록 콜백함수를 설정한다..
// 실제 사용시 ajax 실행을 하면 된다.
quiz.setApi(function (resultList) {
    console.log(resultList);
    $.ajax({
        url: "/tests/hairTest",
        type: "get",
        traditional : true,
        data: {resultList:resultList}, //resultList에 사용자가 선택한 문항이 배열 형태로 저장되어 있다.
        success: function (result) {
            console.log(result)

            quiz.setFinalPage(getTriangleHair(result));

            $(".rec-box").html(getTriangleHair(result));
        },
    });
});

// 결과 페이지 만들기 예시
// css는 해당 페이지 css에 추가하면 적용됨
function getTriangleHair(result) {
    if(result == null || result.length == 0){
        return `일치 안함`;
    }

    let finalPage = ``;

    finalPage += `
    <div class="hairnada-logo">
        <img src="/img/logo.png" alt="로고" height="60px">
    </div>
      <div class="result-box">
        <div class="result-text">
        당신의 얼굴형은&nbsp;
        <span class="result-text-shape">${result[0].shapeName}</span>&nbsp;입니다.
        </div>
        <div class="hair-recommend">당신에게 적합한 헤어 스타일</div>
        <div class="hair-img-box">
    `;

    result.forEach(r => {
        finalPage += `
            <div class="hair-img">
            <div class="img">
              <img
                src="/upload/${r.hairFileUploadPath}/th_${r.hairFileUuid}_${r.hairFileName}"
                alt=""
                class="real-img"
              />
            </div>
            <div class="hair-name">${r.hairName}</div>
          </div>
        `;
    });

    finalPage += `
        </div>
        <div class="button-box">
        <form method="get" action="/hair/hairStyleList">
          <button type="submit" class="next-button">더 많은 헤어스타일을 보고싶다면?</button>
        </form>
        <form method="get" action="/">
          <button class="next-button2">홈 으로</button>
         </form>
        </div>
      </div>
`;

    return finalPage;
}



console.log("examplePage.js");
````

</div>
</details>

<details>
  <summary>quiz-recommedation.js</summary>
  <div markdown="">

````javascript
// 현재 quiz페이지 번호 저장
let pageNo = 0;
// 전체 퀴즈페이지 저장하는 배열
let resultPages = [];
// 선택지 저장하는 배열
let answerList = [];

let maxPage = 0;

let finalPage = ``;

// 최종 결과로 작업할 콜백함수를 저장하는 변수
let callFunc = function () {};

// 기본 스타일 객체
let quizBtnStyle = {
    backgroundColor: "rgb(146, 114, 236)",
    borderRadius: 10,
    color: "white",
    border: "none",
};

let quizMainTitleStyle = {
    fontSize: 26,
    color: "rgb(146, 114, 236)",
};

let quizSubTitleStyle = {
    fontSize: 16,
    color: "black",
};

// btn스타일 적용 함수, bar색상도 통일
function quizBtnStyleFunction() {
    let $btn = $(".quiz-btn-sec__btn");
    $btn.css("background-color", quizBtnStyle.backgroundColor);
    $btn.css("border-radius", `${quizBtnStyle.borderRadius}px`);
    $btn.css("color", quizBtnStyle.color);
    $btn.css("border", quizBtnStyle.border);
    $(".quiz-progress").css("background-color", quizBtnStyle.backgroundColor);
}

// 타이틀 스타일 적용 함수
function quizTitleStyleFunction() {
    let [$quizMainTitle, $quizSubTitle] = [
        $(".quiz-main-title"),
        $(".quiz-sub-title"),
    ];

    $quizMainTitle.css("font-size", `${quizMainTitleStyle.fontSize}px`);
    $quizMainTitle.css("color", quizMainTitleStyle.color);

    $quizSubTitle.css("font-size", `${quizSubTitleStyle.fontSize}px`);
    $quizSubTitle.css("color", quizSubTitleStyle.color);
}

// 페이지 로딩시 스타일적용, 버튼 이벤트 바인딩
$(document).ready(function () {
    quizBtnStyleFunction();
    quizTitleStyleFunction();

    addBtnEvent();
    addQuizBtnEvent();
});

//==========================================

// main페이지 시작하기 버튼 이벤트
function addBtnEvent() {
    $(".rec-box").on("click", ".btn-sec__btn", function () {

        $(".rec-box").html(
            `
      <div class="hairnada-logo">
        <img src="/img/logo.png" alt="로고" height="60px">
      </div>
      <main class="quiz-main">
          <div class="quiz-progress-bg">
            <div class="quiz-count"><span class="current-count">${
                pageNo + 1
            }</span>/<span class="max-count">${maxPage}</span></div>
            <div class="quiz-progress"></div>
          </div>
          <section class="quiz-around">
          </section>
      </main>
      `
        );

        $(".quiz-around").html(resultPages[pageNo]);

        quizTitleStyleFunction();
        quizBtnStyleFunction();
    });
}

// 퀴즈페이지 상단의 bar 조절 함수
function pageBar(maxPage) {
    let $barBg = $(".quiz-progress-bg");
    let $bar = $(".quiz-progress");
    let per = parseInt($barBg.css("width").slice(0, -2)) / maxPage;

    $bar.css("width", per * pageNo);
}

//quiz페이지 버튼 이벤트
function addQuizBtnEvent() {
    $(".rec-box").on("click", ".quiz-btn-sec__btn", function () {
        let maxCount = $(".max-count").text();
        let answer = $(this).data('num');

        answerList.push(answer);
        pageNo++;

        $('.current-count').text(pageNo<maxCount ? pageNo+1: pageNo);

        $(".quiz-around").html(resultPages[pageNo]);
        pageBar(maxPage);

        quizTitleStyleFunction();
        quizBtnStyleFunction();

        if (maxCount == pageNo) {
            setTimeout(function () {
                console.log('ininininini')
                console.log(finalPage)
                // $(".rec-box").html(finalPage);
                callFunc(answerList);
            }, 1000);

            setTimeout(() => {
                $(".quiz-progress-bg").css("transition", "all 0.3s linear");
                $(".quiz-progress-bg").css("transform", "scaleX(0)");
            }, 400);
            //+++++++++++++++++++++++++++++++++++++
            $(".quiz-around").css("transition", "all 1s linear");
            $(".quiz-around").css("opacity", "0");
        }
    });
}

// 버튼 html 생성하는 함수
function makeQuizBtns(btns) {
    let btnHtml = "";
    for (let i = 0; i < btns.length; i++) {
        btnHtml += `<button class="quiz-btn-sec__btn" data-num="${i}">${btns[i]}</button>`;
    }

    return btnHtml;
}

/**
 * 퀴즈 페이지 생성하는 함수
 * btnList는 2중 배열을 사용함
 *
 * @param {Number} numberOfPage
 * @param {String[]} mainTitle
 * @param {String[]} subTitle
 * @param {Array<String[]>} btnList 페이지[버튼]
 *
 * @example
 * quiz.makeQuizPage(
 3,
 ["Q1", "Q2", "Q3"],
 ["당신의 성별은?", "당신의 얼굴 형은?", "당신의 성격은?"],
 [
 ["남", "여"],
 ["둥글다.", "길다.", "계란형이다."],
 ["게으르다.", "부지런하다.", "더럽다.", "착하다."],
 ]
 );
 */
export function makeQuizPage(numberOfPage, mainTitle, subTitle, btnList) {
    maxPage = numberOfPage;

    let pageList = [];
    for (let i = 0; i < numberOfPage; i++) {
        let layout = `
    <section class="quiz-content-sec">
    <div class="quiz-main-title">${mainTitle[i]}</div>
    <div class="quiz-sub-title">${subTitle[i]}</div>
  </section>
  <section class="quiz-btn-sec">
    ${makeQuizBtns(btnList[i])}
  </section>
    `;
        pageList.push(layout);
    }

    resultPages = [...pageList];

    // console.log(resultPages);
}

/**
 * 메인 타이틀 설정 함수 모듈
 *
 * @param {Number} fontSize
 * @param {String} color
 */
export function setQuizMainTitleStyle(fontSize, color) {
    quizMainTitleStyle = {
        fontSize: fontSize,
        color: color,
    };
}

/**
 * 서브 타이틀 설정 함수 모듈
 *
 * @param {Number} fontSize
 * @param {String} color
 */
export function setQuizSubTitleStyle(fontSize, color) {
    quizSubTitleStyle = {
        fontSize: fontSize,
        color: color,
    };
}

/**
 * 버튼 스타일 설정 함수 모듈
 *
 * @param {String} backgroundColor
 * @param {Number} borderRadius
 * @param {String} color
 * @param {String} border
 */
export function setQuizBtnStyle(backgroundColor, borderRadius, color, border) {
    quizBtnStyle = {
        backgroundColor: backgroundColor,
        borderRadius: borderRadius,
        color: color,
        border: border,
    };
}

/**
 *
 * @param {Function} callBack
 */
export function setApi(callBack) {
    callFunc = callBack;
}

/**
 * 결과페이지 html을 설정하는 함수
 *
 * @param {String} finalPageHtml  html형식으로 받으면 출력한다.
 */
export function setFinalPage(finalPageHtml) {
    finalPage = finalPageHtml;
}

// export function getFinalPage() {
//     return finalPage;
// }
````

</div>
</details>

<details>
  <summary>recommedation.js</summary>
  <div markdown="">

````javascript
// 기본 스타일 객체
let btnStyle = {
    backgroundColor: "rgb(146, 114, 236)",
    borderRadius: 10,
    color: "white",
    border: "none",
};

let mainTitleStyle = {
    fontSize: 50,
    color: "rgb(146, 114, 236)",
};

let subTitleStyle = {
    fontSize: 20,
    color: "#222",
    fontWeiht: 500,
};

//============================

// 기본 타이틀
let [mainTitleText, subTitleText] = ["test main title", "test sub title"];

/**
 * main페이지 타이틀(컨텐트) 설정 함수
 *
 * @param {String} mainTitle
 * @param {String} subTitle
 */
export function setMainText(mainTitle, subTitle) {
    mainTitleText = mainTitle;
    subTitleText = subTitle;
}

/**
 * main html을 반환하는 함수
 *
 * @returns main html 반환
 */
export function main() {
    return `
  <div class="hairnada-logo">
    <img src="/img/logo.png" alt="로고" height="60px">
  </div>
  <section class="main">
  <div class="space"></div>
  <section class="around">
    <section class="content-sec">
      <div class="main-title">${mainTitleText}</div>
      <div class="sub-title">${subTitleText}</div>
    </section>
    <section class="btn-sec">
      <button class="btn-sec__btn">시작하기</button>
      <form action="/" method="get">
          <button class="btn-sec__btn2">메인으로</button>
        </form>
    </section>
  </section>
  </section>
  `;
}

/**
 * 메인 타이틀 설정 함수 모듈
 *
 * @param {Number} fontSize
 * @param {String} color
 */
export function setMainTitleStyle(fontSize, color) {
    mainTitleStyle = {
        fontSize: fontSize,
        color: color,
    };
}

/**
 * 서브 타이틀 설정 함수 모듈
 *
 * @param {Number} fontSize
 * @param {String} color
 */
export function setSubTitleStyle(fontSize, color) {
    subTitleStyle = {
        fontSize: fontSize,
        color: color,
    };
}

/**
 * 버튼 스타일 설정 함수 모듈
 *
 * @param {String} backgroundColor
 * @param {Number} borderRadius
 * @param {String} color
 * @param {String} border
 */
export function setBtnStyle(backgroundColor, borderRadius, color, border) {
    btnStyle = {
        backgroundColor: backgroundColor,
        borderRadius: borderRadius,
        color: color,
        border: border,
    };
}

//==============================================

// btn 스타일 설정 함수
function btnStyleFunction() {
    let $btn = $(".btn-sec__btn");
    $btn.css("background-color", btnStyle.backgroundColor);
    $btn.css("border-radius", `${btnStyle.borderRadius}px`);
    $btn.css("color", btnStyle.color);
    $btn.css("border", btnStyle.border);
}

// function btnStyleFunction2() {
//     let $btn = $(".btn-sec__btn2");
//     $btn.css("background-color", btnStyle.backgroundColor);
//     $btn.css("border-radius", `${btnStyle.borderRadius}px`);
//     $btn.css("color", btnStyle.color);
//     $btn.css("border", btnStyle.border);
// }


// 타이틀 스타일 설정 함수(main, sub)
function titleStyleFunction() {
    let [$mainTitle, $subTitle] = [$(".main-title"), $(".sub-title")];

    $mainTitle.css("font-size", `${mainTitleStyle.fontSize}px`);
    $mainTitle.css("color", mainTitleStyle.color);

    $subTitle.css("font-size", `${subTitleStyle.fontSize}px`);
    $subTitle.css("color", subTitleStyle.color);
}

// 스타일 함수 페이지에 반영
$(document).ready(function () {
    btnStyleFunction();
    // btnStyleFunction2();
    titleStyleFunction();
});

console.log("recommendation.js");
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350px" src="https://github.com/songjiho1/HairNada/assets/126428486/6a96c45c-3e5a-4daa-9f6b-559ef5b3e3ad">
</p>
