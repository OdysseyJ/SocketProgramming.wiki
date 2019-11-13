Database System - ITE2038
------
Programming Assignment2
------
연락처 시스템 구성하기 (Web Application + DBMS)
------
##### professor. 차재혁</br>
------

**1. 개요**


* RDBMS에 저장된 연락처를 웹을 통해 검색, 삽입, 수정, 삭제가 가능한 연락처 관리 시스템을 구축하기.</br>
* RDBMS : Relational Database Management System.


**2. 과제 설명**
* 요구사항
  * 주소록은 RDBMS에 저장되어 있다.
  * 연락처에 대하여 검색, 삽입, 수정, 그리고 삭제 기능을 구현한다.
    * 삽입/수정 시, 이름과 전화번호 중복은 허용하고, 공백(null)은 불허한다.
    * 검색 시, 검색어를 입력받아 해당 검색어로 시작하는 이름을 모두 검색한다.
    * 삭제 시, 이름을 입력 받아 완전히 일치하는 연락처를 삭제한다. (단, 삭제 명령 한 번에 하나의 연락처만 삭제 가능하다.)
  * 초기 입력 데이터로 50,000개의 연락처를 갖는다. (연락처 파일(contact.csv) 제공)
  * 프로그램 재실행 시에도 데이터의 유실이 없도록, 연락처 데이터를 파일(학번_이름.csv)로 저장하여 관리한다.

* 선택 - 추가점수
  * 데이터 삽입/수정 시, 웹에서 전화번호가 010으로 시작하는 11자리 숫자가 아닐 경우, 서버에 전송하지 않고 경고 알림을 띄우도록 한다.

* 연락처 파일(contact.csv) 설명
  * 구분자 (Seperator)로 ','(comma)를 사용한다.
  * (name, phone) 2개의 칼럼(Columns)을 갖는다.
  * 50,000개 연락처가 있다. (중복된 이름 없음, 중복된 전화번호 있음)
  * DB에 업로드하는 방법은 자신이 선택한 방법을 사용한 뒤, 자세한 설명을 보고서에 작성.

**3. 사용언어 / 환경**


* HTML, JavaScript / Mac OS


------
### [프로젝트 실행을 위한 환경 세팅]
 * docker 설치
 * git clone https://github.com/OdysseyJ/web.git 을 통해 깃허브 코드 내려받기(혹은 압축 파일)
 * docker pull mysql (mysql 이미지 다운로드받기)
 * clone받은 폴더로 이동.
 * docker-compose up --build 실행 (종료시 docker-compose down)


(조금 기다려주세요, 필요한 이미지 파일 내려받고, 필요한 파일들 다운로드하고, 처음 서버 실행시 50000개의 데이터를 DBMS에 저장시키는데, 쓰기까지 시간이 꽤 걸립니다.)


<img width="569" alt="스크린샷 2019-11-12 오전 12 07 39" src="https://user-images.githubusercontent.com/23691933/68597536-7e843380-04e0-11ea-934e-03fb839fe904.png">

(해당 문구가 나오고, 더이상 스크롤이 위로 올라가지 않으면 세팅 완료입니다.)


------
### [테스트 시나리오]

 * 연락처 관리 웹 페이지로 접속한다. 인터넷 웹 주소창에 127.0.0.1:3000 입력, localhost:3000으로 접속하면 안됨! Ajax요청을 사용했기 때문에 꼭 127.0.0.1:3000으로 접속해주세요!


<img width="300" alt="스크린샷 2019-11-11 오후 4 58 06" src="https://user-images.githubusercontent.com/23691933/68597780-e20e6100-04e0-11ea-948a-f4ae7738d22e.png">

---

 * 초기 입력 데이터친 50,000개의 연락처에 대하여, 본인의 이름을 검색한다.
   * (추가) 본인의 성(ex. '김','이','박'...)과 같은 연락처의 개수를 확인한다.


<img width="300" alt="스크린샷 2019-11-12 오전 12 11 20" src="https://user-images.githubusercontent.com/23691933/68597834-fd796c00-04e0-11ea-8b99-75467533dce1.png">

------

 * 본인의 이름이 연락처에 포함되어 있으면 전화번호를 수정하고, 포함되어 있지 않으면 연락처를 삽입한다.


<img width="300" alt="스크린샷 2019-11-12 오전 12 13 43" src="https://user-images.githubusercontent.com/23691933/68598027-4df0c980-04e1-11ea-9e2c-e43412492186.png">

------

 * 브라우저의 새 창을 열어 접속한다.

<img width="300" alt="스크린샷 2019-11-12 오전 12 20 52" src="https://user-images.githubusercontent.com/23691933/68598573-6e6d5380-04e2-11ea-94a6-48fcc2736b45.png">

------
 * 본인의 이름을 다시 검색한다.

<img width="300" alt="스크린샷 2019-11-12 오전 12 21 17" src="https://user-images.githubusercontent.com/23691933/68598574-6f05ea00-04e2-11ea-953d-bb17b4bf0d9b.png">

------
 * 본인의 연락처를 삭제하고 페이지를 닫는다.

<img width="300" alt="스크린샷 2019-11-12 오전 12 22 52" src="https://user-images.githubusercontent.com/23691933/68598761-bee4b100-04e2-11ea-9bf6-7802bb8a8d42.png">

------
 * 새 창에서 접속하여 본인의 이름을 다시 검색한다.

<img width="500" alt="스크린샷 2019-11-12 오전 12 23 18" src="https://user-images.githubusercontent.com/23691933/68598760-be4c1a80-04e2-11ea-9a9e-3d4daf335e3c.png">

------
 * +++추가구현 : 입력 형식은 010으로 시작하는 11자리 수만 받는다.

<img width="300" alt="스크린샷 2019-11-12 오전 1 09 53" src="https://user-images.githubusercontent.com/23691933/68602142-2998eb00-04e9-11ea-8fce-36c9dc6d11a9.png">

------
### [전체 기술스택에 관한 설명]
* 전체적 앱의 구조도

<img width="451" alt="스크린샷 2019-11-12 오전 1 19 53" src="https://user-images.githubusercontent.com/23691933/68602931-99f43c00-04ea-11ea-9ba7-0eee6c144b8c.png">


* [Dockerfile.dev], [.dockerignore], [docker-compose.yaml], [docker-entrypoint.sh]에 관한 자세한 설명은 아래 블로그에 기술해두었습니다.
  * https://odysseyj.tistory.com/46

* 사용 기술스택
  * Web Application (html + JavaScript)
  * Server (NodeJs / Express / Sequelize)
  * Database (Mysql)

* DB에 데이터를 업로드하는 방법 : Sequelize 사용
  * Sequelize란? : 데이터 베이스 관리를 JavaScript코드로 할 수 있게끔 도와주는 모듈. <br>
* Sequelize를 사용하기 위한 세팅.
##### [config/config.json] : sequelize sync를 위한 환경변수 세팅, host = mysql container
```javascript
"development": {
    "username": "user1",
    "password": "password1",
    "database": "user1",
    "host": "mysql",
    "port": 3306,
    "dialect": "mysql",
    "operatorsAliases": false
...중략
```
##### [models/index.js] : 새로운 sequelize 객체 생성 및 환경변수 넣어주기.
```javascript
const Sequelize = require("sequelize");
const env = process.env.NODE_ENV || "development";
const config = require(__dirname + "/../config/config.json")[env];
const db = {};

const sequelize = new Sequelize(
  config.database,
  config.username,
  config.password,
  config
);

db.User = require("./user")(sequelize, Sequelize);

db.sequelize = sequelize;
db.Sequelize = Sequelize;

module.exports = db;
```
##### [models/user.js] : DBMS에 입력할 데이터 형태 정의
```javascript
module.exports = (sequelize, Sequelize) => {
  return sequelize.define("user", {
    name: {
      type: Sequelize.STRING(30),
      allowNull: false
    },
    number: {
      type: Sequelize.STRING(30),
      allowNull: false
    }
  });
};
```
##### [app.js] : 데이터베이스와 연동하기.
```javascript
...중략
db.sequelize.sync();
...중략
```
### [Sequelize를 통한 쿼리문 작성]
##### [app.js]
```javascript
// 48 lines
// 해당 row를 생성하는 쿼리문.
// 연결된 데이터베이스의 User테이블에서 데이터를 추가하는 쿼리
await db.User.create({
        name: req.body.name,
        number: req.body.number
      });

// 68 lines
// 데이터베이스 내의 User 테이블에서 name이 일치하는 데이터를 모두 찾는 쿼리 (배열 반환)
const sameList = await db.User.findAll({
        where: {
          name: req.body.name
        }
      });

// 74 lines
// 이름에서 성 따오기
var lastName = req.body.name.substring(0, 1);
// 데이터베이스 내의 User 테이블에서 해당 성으로 시작하는 이름을 가진 데이터를 모두 찾는 쿼리 (배열 반환)
const lastNameSameList = await db.User.findAll({
        where: { name: { [Op.like]: lastName + "%" } }
      });

// 104 lines
// 데이터베이스 내의 User 테이블에서 해당 이름을 가진 데이터 1개만 찾는 쿼리
const find = await db.User.findOne({
        where: {
          name: req.body.name
        }
      });

// 111 lines
// 데이터베이스 내의 User 테이블에서 위에서 찾은 이름을 가지고 데이터를 지우는 쿼리
await db.User.destroy({
        where: {
          id: find.dataValues.id
        }
      });

// 132 lines
// 데이터베이스 내의 User 테이블에서 해당 id와 일치하는 녀석을 찾아 업데이트하는 쿼리
await db.User.update(
      { name: req.body.inputname, number: req.body.inputnumber },
      {
        where: {
          id: req.body.id
        }
      }
    );
```
### [소스코드에 대한 설명]
**[form.html]** : 
```javascript
..중략
// 75 lines
document.querySelector(".insert").addEventListener("click", function() {
        var inputname = document.querySelector("#insert_name").value;
        var inputnumber = document.querySelector("#insert_number").value;
        var cell = document.querySelector(".view_list");

        // 화면 초기화
        while (cell.hasChildNodes()) {
          cell.removeChild(cell.firstChild);
        }
        var cell2 = document.querySelector(".result");
        while (cell2.hasChildNodes()) {
          cell2.removeChild(cell2.firstChild);
        }

        // 예외 처리 (01012345678)의 숫자형태만 받기
        if (
          inputnumber.length === 11 &&
          inputnumber.substring(0, 3) === "010"
        ) {
          // Ajax 요청 보내기.
          sendInsertAjax(
            "http://127.0.0.1:3000/insert",
            inputname,
            inputnumber
          );
        } else {
          var result = document.querySelector(".result");
          result.innerHTML = "입력 형식이 올바르지 않습니다. 예) 01012345678";
        }
      });
```
* 특정 버튼에 listener를 달아서 버튼을 누르면 서버로 Ajax요청을 보내는 함수를 부르게끔 구현했습니다.

**[form.html]** : 
```javascript
..중략
// 124 lines
// 삭제 AJAX요청
      function sendDeleteAjax(url, data) {
        // 삭제 요청할 이름 담기
        var data = { name: data };
        // json형태로 만들기
        data = JSON.stringify(data);
        // http request형태로 선언
        var xhr = new XMLHttpRequest();
        // post형식 / 전송할 url 설정
        xhr.open("POST", url);
        // 전송 옵션
        xhr.setRequestHeader("Content-Type", "application/json");
        // 데이터 전송
        xhr.send(data);
        // request에 대한 response
        xhr.addEventListener("load", function() {
          // response에서 온 응답 JSON형태로 파싱
          var result = JSON.parse(xhr.responseText);
          // 결과가 ok인지 아닌지 보기
          if (result.result !== "ok") return;
          // HTML에 띄우기
          document.querySelector(".result").innerHTML =
            result.data + " 삭제성공";
        });
      }
```
* 실제 http request를 보내는 함수입니다. 버튼을 눌렀을 시에 실행되며, 해당 url에게 전달받은 데이터를 담은 request 요청을 보냅니다.
* request에 대한 response를 받았을 때, 받은 결과를 가지고 HTML을 변경해주는 코드도 함께 포함되어 있습니다.

**[app.js]** : 
```javascript
..중략
// 38 lines
// 처음에 "127.0.0.1:3000/"에 접속시 보여주는 html 파일
app.get("/", function(req, res) {
  res.sendFile(__dirname + "/public/form.html");
});
```
처음 홈페이지에 접속한 경우의 url = 127.0.0.1:3000/ 에 대한 라우팅을 처리하는 구문입니다.

**[app.js]** : 
```javascript
..중략
// 44 lines
// insert 작업시 라우팅.
app.post("/insert", async (req, res) => {
  try {
    // 공백 처리
    if (req.body.name !== "" && req.body.number !== "") {
      await db.User.create({
        name: req.body.name,
        number: req.body.number
      });
    }

    // check validation.
    var responseData = { result: "ok", data: req.body };
    res.json(responseData);
  } catch (e) {
    console.log(e);
  }
});
```
삽입 버튼을 누를 경우, 127.0.0.1:3000/insert로 request가 전송되는데, 해당 url을 어떻게 처리할지 결정하는 라우팅 코드입니다.
해당 라우팅에서는 request에 담긴 name이나 number에 대한 공백처리를 한 뒤에, 만약 공백 데이터가 없으면 db를 create하는 쿼리문을
전송합니다. 이후, request에 대한 response를 전송합니다.