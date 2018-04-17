###### 这篇文档涉及了服务器的函数

***

### getAddress
```js
function Server.getAddress();
```
- 返回服务器的地址

### getAllPlayerNames
```js
function Server.getAllPlayerNames();
```
* 无参考信息

### getAllPlayers
```js
function Server.getAllPlayers();
```
* 无参考信息

### getPort
```js
function Server.getPort();
```
- 返回服务器的端口，默认为：19132

### joinServer
```js
function Server.joinServer(serverAddress, port);
```
- 加入给定地址和端口的服务器

### sendChat
```js
function Server.sendChat(message);
```
- 向服务器发送一条信息，类似在聊天中输入

***

```
Server.getAddress();
Server.getAllPlayerNames();
Server.getAllPlayers();
Server.getPort();
Server.joinServer(serverAddress, port);
Server.sendChat(message);
```
