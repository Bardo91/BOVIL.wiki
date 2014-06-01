# UNDERCONSTRUCTION

## Socket Factory
Socket class has a static member to create socket classes (It is only possible to create these socket with this function due to security). These classes are completely "Ready to use", which means that can be use instantly after its creating.

Here is an example o TCP server use and it's other side client.

### Server Side

```cpp
#include <core/comm/Socket.h>
#include "testSocketsServer.h"
#include <iostream>
using namespace BOViL::comm;
int main(void){
	Socket *socket = Socket::createSocket(eSocketType::serverTCP, "2048");
	std::string msg = "";
	do{
		msg.clear();
		socket->receiveMsg(msg);
		std::cout << "Received: " << msg << std::endl;
	}while(std::strcmp(msg.c_str(), "QUIT"));
	delete socket;
	return 0;
}
```
### Client Side 
```cpp
#include <core/comm/Socket.h>
#include "testSocketClient.h"
#include <iostream>
using namespace BOViL::comm;
int testSocketClient(std::string _ip, std::string _port){
	Socket *socket = Socket::createSocket(eSocketType::clientTCP, "2048", "localhost");
	std::string msg = "Hello world";
	do {
		std::cin >> msg;
		std::cout << "Send: " << msg << std::endl;
		socket->sendMsg(msg);
	} while(std::strcmp(msg.c_str(), "QUIT"));
	delete socket;
	return 0;
}
```
If multi-threading is needed read the following section.

## ServerMultiThreadTCP

In case of a server that accept multiple connection here is the example code:

```cpp
#include <core/comm/ServerMultiThreadTCP.h>

#include <vector>
#include <map>
#include <iostream>
int main(int _argc, char** _argv){
	std::map<std::string, std::string> hashMap = parseArgs(_argc, _argv);

	BOViL::comm::ServerMultiThreadTCP server(hashMap["PORT"]);

	bool run = true;

	while(run){
		int noConn = server.requestNoConnections();
		for(int i = 0 ; i < noConn ; i++){
			std::vector<std::string> msgs;
			if(server.readMsgsFrom(msgs, i)){
				for(unsigned int j = 0 ; j < msgs.size() ; j++){
					std::cout << "Data from thread " << i << ": " << msgs[j] << std::endl;
				}
			}
		}

	}
	system("PAUSE");
	return 0;
}
```

Clients are the same