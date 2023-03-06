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

### 7.  func HandleKGRound4VssCheck(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round4 Vss Check data structure.

The function of this function is to Process the calculation process of ec keygen round4 Vss Check.

### 8.  func HandleKGRound4DeCom(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round4 commitment data structure.

The function of this function is to Process the calculation process of ec keygen round4 commitment. 

### 9.  func HandleKGRound5SquareFee(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round5 SquareFee data structure.

The function of this function is to Process the calculation process of ec keygen round5 SquareFee.

### 10.  func HandleKGRound5Hv(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round5 HvProve data structure.

The function of this function is to Process the calculation process of ec keygen round5 HvProve. 

### 11.  func HandleKGRound6ComCheck(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round6 commitment check data structure.

The function of this function is to Process the calculation process of ec keygen round6 commitment check. 

### 12.  func HandleKGRound6SquareFeeCheck(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round6 SquareFee Check data structure.

The function of this function is to Process the calculation process of ec keygen round6 SquareFee Check. 

### 13.  func HandleKGRound6HvCheck(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round6 HvProve Check data structure.

The function of this function is to Process the calculation process of ec keygen round6 HvProve Check. 

### 14.  func HandleKGRound6Msg(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round6 data structure.

### 15.  func HandleKGRound7Msg(conn net.Conn,content string)

`conn` is the socket connection.

`content` is the EC KeyGen Round7 data structure.















