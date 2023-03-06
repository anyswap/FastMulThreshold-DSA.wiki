### 1. func handleMessage(conn net.Conn,msg string)

`conn` is the socket connection.

`msg` is the message sending to socket server.

The function of this function is to obtain and process the received messages from the socket server. 

### 2.  func HandleKGRound0Msg(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round0 data structure.

The function of this function is to Process the calculation process of ec keygen round0. 

### 3.  func HandleKGRound1Msg(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round1 data structure.

The function of this function is to Process the calculation process of ec keygen round1. 

### 4.  func HandleKGRound2SquareFreeProve(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round2 SquareFree Prove data structure.

The function of this function is to Process the calculation process of ec keygen round2 SquareFree Prove. 

### 5.  func HandleKGRound2VssShare(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round2 Vss Share data structure.

The function of this function is to Process the calculation process of ec keygen round2 Vss Share. 

### 6.  func HandleKGRound3Msg(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round3 data structure.

The function of this function is to Process the calculation process of ec keygen round3. 








