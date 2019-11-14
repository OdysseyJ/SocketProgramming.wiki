Computer Network - ENE4019
------
Programming Assignment1
------
Assignment1 (TCP Socket Programming - Server/Client File Download)
------
##### professor. 이춘화</br>
------

**1. 개요**


* TCP Socket을 이용해 Client-Server 구조의 File Download 시스템을 구현한다.</br>
  * TCP(Transmisson Control Protocol) : 통신 규약중의 하나로 신뢰성있는 패킷 전송 기능을 제공한다. 
  * Socket : 프로세스가 네트워크를 통해서 데이터를 주고받기 위한 통로
  * Client-Server : 서버와 클라이언트 구조의 인터넷 통신 방식


**2. 과제 설명**
* 요구사항
  * P2P 방식의 스워밍 프로토콜을 완성하기 전 단계로 CS 방식의 파일 청크 다운로드 클라이언트 피어와 서버 피어를 구현한다.
  * 클라이언트로 동작하는 피어와 서버로 동작하는 피어는 일대일로 TCP 연결을 맺고, 클라이언트가 파일 청크를 일방적으로 다운로드 한다.
  * 이 경우 블록킹 방식의 IO로 충분하여, 쓰레드 방식의 통신이 필요없다. 나머지 사항은 별도 문서의 스워밍 프로토콜을 기준으로 한다.


**3. 사용언어 / 환경**


* Java / Mac OS

------
### [전체 구조]

<img width="348" alt="스크린샷 2019-11-14 오전 12 39 14" src="https://user-images.githubusercontent.com/23691933/68778942-377c7680-0677-11ea-80fd-7d56540ab77c.png"></br>

Server에 존재하는 파일을 여러개의 청크 형태로 쪼갠 뒤,<br>
Client가 서버에 접속해 이를 일방적으로 다운로드받는 형식이다.

------
### [테스트 시나리오]
 * 다운로드받은 파일의 Client_Server 폴더로 이동하면 2개의 폴더가 있다. 폴더를 두개로 나누어놓은 이유는 각각 두개의 컴퓨터에서 따로 실행 되는것을 가정한 것이다.

<img width="591" alt="스크린샷 2019-11-13 오후 8 10 13" src="https://user-images.githubusercontent.com/23691933/68762181-055c1c00-0659-11ea-84c7-d3cf82c6b68b.png"></br>

 * Server 폴더로 이동하면 Server_Peer.java와 files 폴더가 있다.

<img width="589" alt="스크린샷 2019-11-13 오후 8 09 59" src="https://user-images.githubusercontent.com/23691933/68762293-3b999b80-0659-11ea-8dcc-c1dd026cf5b2.png"></br>

 * Server/files 폴더에는 서버에서 클라이언트로 전송할 파일인 test.pdf파일이 있다.

<img width="591" alt="스크린샷 2019-11-13 오후 8 10 07" src="https://user-images.githubusercontent.com/23691933/68762298-405e4f80-0659-11ea-9cae-b6e880a08df7.png"></br>

 * Client 폴더에는 Client_Peer.java와 files 폴더가 있다.

<img width="591" alt="스크린샷 2019-11-13 오후 8 09 46" src="https://user-images.githubusercontent.com/23691933/68762544-b9f63d80-0659-11ea-8d0e-560f7b62a651.png"></br>

 * Client/files 폴더는 현재 비어있고, Server에서 다운로드 받은 파일이 저장되는 곳이다.

<img width="591" alt="스크린샷 2019-11-13 오후 8 09 42" src="https://user-images.githubusercontent.com/23691933/68762543-b9f63d80-0659-11ea-993f-5746c18508bc.png"></br>

 * 맥을 기준으로, 터미널을 2개 실행시킨다.

<img width="581" alt="스크린샷 2019-11-13 오후 8 25 06" src="https://user-images.githubusercontent.com/23691933/68762694-0772aa80-065a-11ea-855b-f55b444ae163.png"></br>

<img width="581" alt="스크린샷 2019-11-13 오후 8 25 06" src="https://user-images.githubusercontent.com/23691933/68762694-0772aa80-065a-11ea-855b-f55b444ae163.png"></br>

 * 하나의 터미널에서, Server폴더로 이동한다.

<img width="648" alt="스크린샷 2019-11-13 오후 8 05 54" src="https://user-images.githubusercontent.com/23691933/68762702-0a6d9b00-065a-11ea-9b76-b370e1be6a56.png"></br>

 * javac를 통해 컴파일하고, java를 통해 실행시킨다. 사용법 : java Server_Peer <개방포트> <공유할파일이름>

<img width="453" alt="스크린샷 2019-11-13 오후 8 06 59" src="https://user-images.githubusercontent.com/23691933/68762704-0b063180-065a-11ea-9c8b-12655efd4241.png"></br>

 * 다른 터미널에서, Client 폴더로 이동한다.

<img width="440" alt="스크린샷 2019-11-13 오후 8 10 29" src="https://user-images.githubusercontent.com/23691933/68762706-0b063180-065a-11ea-8811-5f95cae7a11b.png"></br>

 * 마찬가지로 javac를 통해 컴파일하고, java를 통해 실행시킨다. 사용법 : java Client_Peer <연결할 서버 IP> <개방포트> <다운로드할파일이름>

<img width="453" alt="스크린샷 2019-11-13 오후 8 10 43" src="https://user-images.githubusercontent.com/23691933/68762708-0b063180-065a-11ea-88fd-6c25e0724b80.png"></br>


 * 여기까지 과정을 완료했다면, Client/files 폴더에 test.pdf파일이 성공적으로 다운로드 된 것을 볼 수 있다.

<img width="595" alt="스크린샷 2019-11-13 오후 8 12 05" src="https://user-images.githubusercontent.com/23691933/68763148-173ebe80-065b-11ea-9273-2cb997c438fb.png"></br>

---
### [소스코드에 관한 설명]

**[Client/Client_Peer.java]** : 
```java
socket = new Socket(serverIP, port);
if (!socket.isConnected()) {
	System.out.println("Socket Connect Fail");
	System.exit(0);
}
```
해당 IP와 Port로 소켓 연결을 시도합니다. 수업시간에 배웠던 handshaking 등의 과정은 모두 Socket객체 내부에서 이루어집니다.

**[Client/Client_Peer.java]** : 
```java
// Create inpusStream and get files
InputStream InputStream = socket.getInputStream();
byte[] buffer = new byte[chunkSize];
int readBytes;
while ((readBytes = InputStream.read(buffer)) != -1) {
	fos.write(buffer, 0, readBytes);
	chunkNum++;
}
```
소켓에서 데이터를 받을 Input Stream을 받은 뒤에, buffer를 통해 InputStream에서 데이터를 읽어들입니다. 읽어들인 데이터들을 파일에 씁니다.

**[Server/Server_Peer.java]** : 
```java
// Cunking files with 10KB and save it to data[][]
	public static byte[][] file_chunking(File f) throws IOException {
		chunkSize = 1024 * 10;
		chunkNum = (int) Math.ceil((double) f.length() / chunkSize); // Calculate chunk number
		int numRead = 0;

		FileInputStream fis = new FileInputStream(f);
		BufferedInputStream bis = new BufferedInputStream(fis);

		data = new byte[chunkNum][];
		for (int i = 0; i < chunkNum; i++) {
			data[i] = new byte[chunkSize];
		}
		int chunkIndex = 0;

		// Read bytes from file
		while (chunkIndex < chunkNum && (numRead = bis.read(data[chunkIndex], 0, data[chunkIndex].length)) != -1) {
			chunkIndex++;
		}
		bis.close();
		fis.close();

		return data;
	}
}
```
파일을 1024 * 10 (10KB)의 청크로 나누어 byte[][]타입의 data에 저장시키는 메서드입니다.


FileInputStream과 버퍼를 통해 파일을 읽어들입니다.


**[Server/Server_Peer.java]** : 
```java
// Directory path where file exist.
Path p = Paths.get(System.getProperty("user.dir"), file_dir);
```
System.getProperty("user.dir")를 통해 현재 실행되고 있는 프로그램이 있는 폴더 경로를 받아오고, file_dir를 더해서 경로 객체를 만듭니다.

**[Server/Server_Peer.java]** : 
```java
File sendFile = new File(p.toString(), filename);
if (!sendFile.exists()) {
	System.out.println("There is no " + filename + " in files directory");
// File Chunking by 10KB and save it to data.
data = file_chunking(sendFile);
		}
```
경로 객체를 통해 해당 경로에 있는 파일 객체를 선택합니다. 이후 선택한 파일을 청크로 나누어줍니다.

**[Server/Server_Peer.java]** : 
```java
// Socket Start
welcomeSocket = new ServerSocket(port);
// Listen port and waiting clients connection.
connectionSocket = welcomeSocket.accept();
```
서버 소켓을 먼저 포트로 열어준 후에, 해당 포트로 들어오는 요청을 대기하다가 새로운 요청이 들어오면 이를 받아 connectionSocket을 만들어줍니다.

**[Server/Server_Peer.java]** : 
```java
// Create outputStream and send data to socket.
OutputStream OutputStream = connectionSocket.getOutputStream();
for (int i = 0; i < data.length; i++) {
	OutputStream.write(data[i]);
}
```
data에는 청크로 나눈 파일이 들어있는데, 이를 outputStream을 통해 클라이언트에게 내보내줍니다.
