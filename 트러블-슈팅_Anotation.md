## @ResponseBody 에러
#### 1. 문제 발생
유저 닉네임을 출력해보는 테스트를 하려고 했는데 
```
WARNING: 웹 애플리케이션 [ROOT]이(가) JDBC 드라이버 [net.sf.log4jdbc.sql.jdbcapi.DriverSpy]을(를) 등록했지만, 
웹 애플리케이션이 중지될 때, 해당 JDBC 드라이버의 등록을 제거하지 못했습니다. 메모리 누수를 방지하기 위하여, 등록을 강제로 제거했습니다.
12월 05, 2024 5:26:13 오후 org.apache.catalina.loader.WebappClassLoaderBase clearReferencesJdbc
WARNING: 웹 애플리케이션 [ROOT]이(가) JDBC 드라이버 [oracle.jdbc.OracleDriver]을(를) 등록했지만,
웹 애플리케이션이 중지될 때, 해당 JDBC 드라이버의 등록을 제거하지 못했습니다. 메모리 누수를 방지하기 위하여, 등록을 강제로 제거했습니다.
12월 05, 2024 5:26:15 오후 org.apache.jasper.servlet.TldScanner scanJars
INFO: 적어도 하나의 JAR가 TLD들을 찾기 위해 스캔되었으나 아무 것도 찾지 못했습니다. 
스캔했으나 TLD가 없는 JAR들의 전체 목록을 보시려면, 로그 레벨을 디버그 레벨로 설정하십시오. 
스캔 과정에서 불필요한 JAR들을 건너뛰면, 시스템 시작 시간과 JSP 컴파일 시간을 단축시킬 수 있습니다.
```
자꾸 에러가 발생했다.. 
controller에서 
```
@GetMapping(value="/api/sideBarUser", produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
	public List<UserVO> sideBarUsers() {
		log.warn("유저목록");
		List<UserVO> list = service.getUserList();
		if(list.size() > 0) {
			list.forEach(li -> {
				log.warn(li.getUserEmail());
			});
		}
		
    	return list;
	}
```
console도 잘 출력되었고
```
const [userList, setuserList] = useState([]);
    
    const getUserList = async () => {
        // 2. 유저 목록 데이터 받아오기
        const resp = await axios.get('/api/sideBarUser');
        const data = resp.data;
        console.log(data); // 확인용
        
        // 3. 유저 목록 데이터를 상태값(state)에 할당
        setuserList(data);
    }; 
```
React에서도 잘 출력됐다.

![문제 발생](https://github.com/user-attachments/assets/87bc1460-9f25-4a6b-bb0c-3eb363a7ac65)

<br>

#### 2. 문제 해결
@ResponseBody 이걸 안적어줘서였다.
내가 사용한 컨트롤러는 RestController가 아닌데 자꾸 비동기로 
보내려고 하니까 에러 났던 것.
직접적인 해결책은 아니었고 
애플리케이션 흐름이 바뀌면서 JSP 렌더링 및 JDBC 연결 해제 문제
가 간접적으로 해결되었을 가능성이 있어보였다.
