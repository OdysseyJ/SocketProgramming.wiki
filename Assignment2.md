Computer Network - ENE4019
------
Programming Assignment2
------
Assignment2 (TCP Socket Programming - Bittorrent Swarming Protocol)
------
##### professor. 이춘화</br>
------

**1. 개요**


* TCP Socket을 이용해 Bittorrent의 Swarming Protocol을 구현한다.</br>
  * TCP(Transmisson Control Protocol) : 통신 규약중의 하나로 신뢰성있는 패킷 전송 기능을 제공한다. 
  * Socket : 프로세스가 네트워크를 통해서 데이터를 주고받기 위한 통로
  * Bittorrent Swarming Protocol : 특정 파일을 청크단위로 나눈 뒤, 네트워크의 구성원인 피어가 파일을 다운로드받는 클라이언트이자 파일을 전송해주는 서버가 되는 P2P방식의 프로토콜이다.


**2. 과제 설명**
* 요구사항
  * BitTorrent-like 스워밍 프로토콜을 구현한다 내용은 아래의 별도 문서에 기술된 Swarming Protocol을 참고한다.
  * 각 피어는 한 피어로부터 청크를 3개까지 다운로드받은 후, 이 연결을 종료하고 난 후 다른 피어와 새로운 TCP 연결을 맺어 청크를 다운로드받는 과정을 반복한다.
  * Optional Implementation
* Optional Implementation
  * 다음의 선택적 기능을 구현하는 경우에는, 보너스 크레딧이 주어진다. 피어는 3명의 friend를 유지한다. 즉 피어는 TCP 연결을 설정하고 난 후, 다운로드받을 청크가 있는 한 friend관계를 유지한다. 이를 위해 피어는
    * 3개의 download neighbor 쓰레드를 생성하여 수행한다.
    * 피어(upload neighbor thread)는 3개의 청크를 다운로드 받은 후에, 혹은 5초가 지나면 갱신된 bit map을 friend peer에게 보낸다.
    * 10초동안 청크 다운로드가 이루어지지 않으면 해당 피어를 포기하고, 다른 피어와 friend 관계를 맺어 청크 다운로드를 시도한다.
* 주의사항
  * 과제 2의 구현시 클라이언트에서 발생할 수 있는 쓰레드 동기화(thread synchronization) 문제도 고려되어야 한다. 쓰레드 동기화는 두 download neighbor 쓰레드가 동시에 동일한 청크를 다운로드받아 write할 때, 발생할 수 있는 쓰레드간 간섭 문제를 의미한다. 쓰레드 동기화 문제에 대한 이해와 대처기법(즉 자바 프로그램 코드)를 가능한 선에서 제출 문서에 요약해서 정리하도록 한다.
  * 스워밍 프로토콜의 upload neighbor thread와 download neighbor thread의 interaction이 이루어질 수 있도록 command message와 response message가 적절히 정의되어야 한다. 즉 bit map push 메세지와 chunk fetch message 메세지 및 이들의 response 메시지를 정의하고, 그 내용을 제출하는 설계 및 구현 문서에 포함하여야 한다.
  * 프로그램의 설계와 구조의 기술 외에도 제출된 프로그램을 컴파일 및 실행하는 방법을 단계별로 정확하게 기술하여야 한다. 또한 소스코드를 단순히 이 문서에 포함시켜 포함하여 출력하지 않도록 한다. 프로그램 test시 기술된 절차를 그대로 따랐음에도 불구하고 프로그램이 수행되지 않는 경우에는 제출 프로그램이 동작하지 않는 것으로 간주한다.


**3. 사용언어 / 환경**


* Java / Mac OS

------
### [별도 문서에 기술된 Swarming Protocol]

<img width="726" alt="스크린샷 2019-12-01 오후 7 55 49" src="https://user-images.githubusercontent.com/23691933/69912963-9c580f00-1474-11ea-9121-8d52d04325e7.png">

1. 네트워크 안에 5명의 피어가 있다고 가정한다. (1명의 seeder와 4명의 leechers)
1. 이번 과제를 위한 tracker는 존재하지 않는다. 모든 configuration information은 시작시에 주어진다.
1. peer는 network information의 형태로 주어진다 (IP address and TCP port number of all the nodes), 따라서 bootstrapping을 위한 tracker는 필요 없음.
1. TCP port는 peer가 neighbor node로부터의 connection요청을 받아들이는 부분이다.
1. 해당 configuration 정보는 static하고, 피어의 관계쉽은 항상 같은 방식으로 남는다고 가정한다.
1. seeder는 leechers와 공유할 data file을 가지고 있다. 그리고 그 파일은 10KB의 청크로 나뉘어 있어 피어 사이에서 swarm될수 있다.
1. 시더를 포함한 모든 피어들은, 2개의 쓰레드를 가진다. 하나는 서버처럼 행동하면서 자신이 가지고 있는 청크를 neighbor peer에게 업로드해주는 쓰레드이고, 다른 하나는 클라이언트처럼 행동하면서 neighbor peer로부터 chunks를 다운로드받는다.
1. 다른 neighbor가 listening port에 접근하면, 서버 스레드는 다른 request를 받아들이는 상태로 되돌아가고, 해당 neighbor의 request를 처리하는 새로운 instance thread를 만든다.
1. 새롭게 생성된 instance는 missing chunk에 대한 요청이 들어오면 자신의 현재 chunk bitmap에 대한 정보를 전송해준다.
1. 최대 3개의 chunk가 같은 upload peer에 의해 다운로드 될 수 있고, 클라이언트 스레드는 3개의 청크를 받고나면 다른 피어에게로 이동한다.
1. log message를 보는 것만으로도 swarming과정을 볼 수 있도록 모든 피어간의 메세지 교환은 1초간의 간격을 두고 진행한다.

* 새로운 command-line window를 만들고, seeder의 프로세스를 실행시킨 뒤, 첫번째 쌍은 자기 자신과 일치하는  5쌍의 IP와 TCP port tuple들을 다른 사람과 공유하고 싶은 파일의 이름과 함께 제공한다.
* 4개의 leecher process 를 5개의 tuple들 (첫번째는 자기자신을 의미)과 함께 separate된 window에서 실행시킨다. 어떤 파일을 찾을 것인지에 대한 정보 또한 command line argument로 제공한다. 이것은 Peer들이 서로 다른 머신에서도 동작할 수 있다는것을 보여준다.
* 각각의 피어는 1개의 neighbor set을 선택한 뒤, 선택한 neighbor의 listening port로 접속한다. 만약 connection request가 5초안에 응답하지 않을 경우, 다른 피어에게 다시 시도한다. (하나의 피어는 최대 1개의 upload neighbor만 가지지만, download peer는 여러개를 동시에 가질 수 있다.) connection이 생성되면, client thread는 server의 chunkmap에 대한 요청을 보낸다.
* client thread는 chunk id list를 serving peer로부터 전달받아서, missing chunk를 찾기 위해 자신의 chunk id list와 비교한다. 그리고 나서 새로운 fetch를 포함해서 자신의 chunkmap을 업데이트한다.
* 클라이언트는 3개의 다운로드가 끝나거나, 원하는 청크가 없으면 연결을 종료하고 다른 피어에게 전환한다.
* peer가 모든 파일의 chunk를 받으면, 그것들은 디스크에 저장되기 위한 파일을 생성하기 위해 합쳐진다. 이후에, peer는 네트워크에 남아서 seeder로 남아서 다른 피어들이 swarming하는 과정을 돕는다
* 피어는 transfer/receipt events마다 메세지를 출력해 콘솔에서 활동 내역을 볼 수 있어야 하고, 누군가 p2p file swarming과정을 볼 수 있도록 해야 한다. 구체적으로, log message가 dumped 될 경우, connection request를 받은 경우, chunk를 receive/send하는 경우, bitmap을 전송하는 경우, 특정 청크를 요청하는 경우, 특정 request요청을 받은 경우들을 포함해야 한다.

------
### [프로젝트 설계]

* 기본 프로젝트 설계
<img width="398" alt="스크린샷 2019-12-02 오전 12 28 05" src="https://user-images.githubusercontent.com/23691933/69916150-a260e680-149a-11ea-9c31-97ca5c39c084.png">

해당 프로젝트는 5명의 피어가 10KB로 나누어진 청크를 서로 교환하면서 파일 공유를 하게끔 구현해야 한다. 해당 피어는 파일을 다운로드받는 동시에 다른 피어에게 파일청크를 공유하는 역할을 동시에 수행해야 한다.

<img width="419" alt="스크린샷 2019-12-02 오전 12 49 04" src="https://user-images.githubusercontent.com/23691933/69916360-8e6ab400-149d-11ea-8d92-5684c4fd7540.png">

피어는 여러개의 쓰레드를 가지고, 클라이언트 역할을 하는 쓰레드가 서버쓰레드에게 연결을 요청하면 해당 서버쓰레드는 자신의 연결을 Upload 쓰레드에게 위임시키고 자신은 다시 다른 쓰레드의 연결을 대기하는 상태로 바뀐다. 따라서 구현상 [클라이언트 역할을 하는 쓰레드], [server의 역할을 하는 쓰레드], 그리고 [uploader의 역할을 하는 쓰레드], 마지막으로 [해당 쓰레드들을 만들어주는 메인 쓰레드]가 필요할 것이다.

<img width="447" alt="스크린샷 2019-12-02 오전 1 02 58" src="https://user-images.githubusercontent.com/23691933/69916540-83b11e80-149f-11ea-88c1-be0b0b75b245.png">

피어는 한 쓰레드에서 청크를 3개 다운로드 받거나, 다운로드 받을 청크가 없으면, 처음에 제공받은 configuration을 가지고 다른 쓰레드에게 연결 요청을 한다.

* Optional Implement
<img width="413" alt="스크린샷 2019-12-02 오전 1 21 01" src="https://user-images.githubusercontent.com/23691933/69916726-089d3780-14a2-11ea-941a-8695cbe49113.png">

------
### [프로젝트 구조]
<img width="617" alt="스크린샷 2019-12-01 오후 9 18 31" src="https://user-images.githubusercontent.com/23691933/69913949-a2082180-1481-11ea-9ae9-14bd80a7f95e.png">

bittorrent라는 폴더 아래에 Peer1부터 Peer5까지 5개의 폴더가 있고, 각각의 폴더에는 files, config 폴더와 4개의 java file (ClientThread.java, Peer.java, ServerThread.java, UploadThread.java)가 들어있다.

<img width="625" alt="스크린샷 2019-12-01 오후 9 41 16" src="https://user-images.githubusercontent.com/23691933/69914084-522a5a00-1483-11ea-86c6-db9c3337dc36.png">

files폴더에는 swarming protocol을 통해 공유하고 싶은 파일이 들어있다. (여기서는 test.pdf) 만약 파일이 들어있다면 해당 피어는 Seeder가 된다.

<img width="617" alt="스크린샷 2019-12-01 오후 9 41 10" src="https://user-images.githubusercontent.com/23691933/69914080-4fc80000-1483-11ea-9ca6-b1d8237a0c5a.png">

config폴더에는 기본적으로 제공되는 Peer들의 configuartion 정보가 들어있는 config.txt파일이 들어있다.

<img width="645" alt="스크린샷 2019-12-01 오후 9 42 56" src="https://user-images.githubusercontent.com/23691933/69914118-ae8d7980-1483-11ea-90a5-57083938b3eb.png">

<img width="635" alt="스크린샷 2019-12-01 오후 9 42 51" src="https://user-images.githubusercontent.com/23691933/69914117-ae8d7980-1483-11ea-87ca-7b84da863bdc.png">

현재 나는 Peer1을 Seeder로 설정하기 위해 files 폴더에 공유하기를 원하는 파일 test.pdf를 넣어두었고, 해당 Peer1의 config.txt파일을 위와같이 설정했다. 파일은 IP와 TCP port number의 쌍으로 이루어져 있으며, 첫번째줄은 자기 자신의 정보이고, 나머지 4줄은 다른 피어들의 정보들이다.

<img width="613" alt="스크린샷 2019-12-01 오후 9 46 15" src="https://user-images.githubusercontent.com/23691933/69914146-0cba5c80-1484-11ea-8515-a3c5fdeea95c.png">

마찬가지로 Peer2폴더 또한 같은 구조로 되어있다.

<img width="619" alt="스크린샷 2019-12-01 오후 9 46 21" src="https://user-images.githubusercontent.com/23691933/69914147-0d52f300-1484-11ea-9fec-e1a1215dc2e3.png">

다만 Peer1만 Seeder로 설정할 것이기 때문에, 해당 files 폴더에 test.pdf파일을 따로 넣어주지 않아 비어있는 상태이다.

<img width="638" alt="스크린샷 2019-12-01 오후 9 46 29" src="https://user-images.githubusercontent.com/23691933/69914148-0d52f300-1484-11ea-8517-8a58892d48b0.png">

해당 Peer2의 config.txt를 읽어보면 마찬가지로 첫번째줄에 자기 자신의 정보를 담고 있고, 나머지 4줄에 다른 Peer들의 정보를 담고 있는 것을 볼 수 있다.

------
### [테스트 시나리오 - MAC]
<img width="231" alt="스크린샷 2019-12-01 오후 9 45 39" src="https://user-images.githubusercontent.com/23691933/69914179-69b61280-1484-11ea-9328-ca9a6095e126.png">

터미널을 켜서 Peer1폴더로 이동한다.

<img width="328" alt="스크린샷 2019-12-01 오후 9 50 12" src="https://user-images.githubusercontent.com/23691933/69914198-9c600b00-1484-11ea-8526-0c9911a6fa28.png"><br>

<img width="417" alt="스크린샷 2019-12-01 오후 9 50 26" src="https://user-images.githubusercontent.com/23691933/69914199-9c600b00-1484-11ea-89f4-d1ebee62c1d6.png">

javac Peer.java를 console에 입력하면, 해당 폴더에 클래스 파일이 생긴다.

<img width="497" alt="스크린샷 2019-12-01 오후 9 53 07" src="https://user-images.githubusercontent.com/23691933/69914227-fcef4800-1484-11ea-88e7-b15b2c80942f.png">

java HeapMemoryOption ClassFileName ConfigFileName TorrentFileName 을 입력한다.<br>
예를들어 나의 테스트 예제 java -Xmx1g Peer config.txt test.pdf는 <br>
1gb의 힙을 가진 Peer라는 클래스파일을 실행시키고, config.txt와 test.pdf는 각각 config, files폴더에 있는 config파일과 공유하고자 하는 파일의 이름이다. 힙은 최소한 전송하려는 파일의 크기보다 커야만 하는데, 그 이유는 전송하려는 데이터를 모두 static byte[]안에 저장시키기 때문이다. <br>
이후 해당 콘솔이 아닌 새로운 콘솔을 띄운다.


<img width="503" alt="스크린샷 2019-12-01 오후 9 59 32" src="https://user-images.githubusercontent.com/23691933/69914291-e1d10800-1485-11ea-94a7-57870b8c1b0d.png">

새로운 콘솔에서는 Peer2로 이동한 뒤, 1번 과정에서 했던<br>
javac Peer.java<br>
java -Xmx1g Peer config.txt test.pdf를 진행해주면 된다.


또다시 새로운 콘솔을 3개 더 켜서, 3개의 Peer3, Peer4, Peer5에 관해서도 같은 과정을 진행해 주면 된다.

<img width="1056" alt="스크린샷 2019-12-01 오후 10 06 27" src="https://user-images.githubusercontent.com/23691933/69914368-dcc08880-1486-11ea-9fd7-b816bcaab196.png">

최종적으로, 위와 같은 실행 환경이 구성될 것이다.

<img width="1050" alt="스크린샷 2019-12-01 오후 10 07 51" src="https://user-images.githubusercontent.com/23691933/69914375-0c6f9080-1487-11ea-9661-9b996f11b4c5.png">

전송하려는 파일의 크기에 따라 걸리는 시간이 다르겠지만, 파일을 다 다운로드 받게 되면 서버와 클라이언트, 업로드 쓰레드가 모두 종료되게 되고, 프로세스가 자동으로 종료되면서 콘솔 화면으로 나온다.

<img width="607" alt="스크린샷 2019-12-01 오후 10 09 13" src="https://user-images.githubusercontent.com/23691933/69914399-4b9de180-1487-11ea-97a6-c9dd655f76ee.png">
<img width="614" alt="스크린샷 2019-12-01 오후 10 09 18" src="https://user-images.githubusercontent.com/23691933/69914400-4b9de180-1487-11ea-8710-6437406459f8.png">
<img width="617" alt="스크린샷 2019-12-01 오후 10 09 25" src="https://user-images.githubusercontent.com/23691933/69914401-4c367800-1487-11ea-89db-0401dad59748.png">
<img width="621" alt="스크린샷 2019-12-01 오후 10 09 30" src="https://user-images.githubusercontent.com/23691933/69914402-4c367800-1487-11ea-8178-c15fd4f542ca.png">
<img width="612" alt="스크린샷 2019-12-01 오후 10 09 37" src="https://user-images.githubusercontent.com/23691933/69914403-4c367800-1487-11ea-8c96-9f947188268f.png">

이후 해당 폴더로 이동해보면 files 폴더에 시더(Peer1)의 test.pdf파일이 Peer2, Peer3, Peer4, Peer5에게도 다운로드 되어 있는 것을 볼 수 있다.

------
### [콘솔 로그에 대한 분석]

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
