1.  dcrm_getReqAddrNonce(account string) string

account is the fusion account that initiated the req addr.

The return value is the nonce value of the application address of the fusuon account.

==========================================================================

2.  dcrm_reqDcrmAddr(raw string) string

The ‘raw’ is a signed special transaction for application of address. The nonce of the transaction is obtained through the rpc dcrm_getReqAddrNonce function. The data format is:  

{
"TxType":"REQDCRMADDR",
"GroupId":"XXX",
"ThresHold":"XXX",
"Mode":"XXX",
"TimeStamp":"XXX",
"Sigs":"Sig1 | Sig2 | ... | SigN"   //Separate with |
}

model = “0” Indicates self-organizing network mode
model = “1” Indicates non-self-organizing network mode

threshold is the threshold value, such as 3/3 or 2/3.

timestamp:The time when the user initiates this application address.

Sig1 --- SigN: The enodes of N administrators who jointly apply for a shared account will generate a signature sigN from their respective accounts (empty when mode = 1).
The format of enode is pubkey@IP:PORT, and the signature object of sigN is enode's pubkey
sigN = "pubkey@IP:PORT" + hex.EncodeToString(crypto.Sign(crypto.Keccak256(pubkey), privateKey))

The return value is the key of the address.

====================================================================================

3. dcrm_getCurNodeReqAddrInfo(geter_acc string) string

geter_acc is the login user account corresponding to the node calling the rpc.

The return value is the unprocessed req addr information in the current rpc node, the format is:
{

"jsonrpc":"2.0",

"id":67,

"result":
{

"Data":
[
{"Key":"xxxxx","Account":"xxxxx","Cointype":"xxxx","GroupId":"xxxx","Nonce":"xxxx","ThresHold":"xxxx","Mode":"xxxx","TimeStamp":"xxxxx"},
{"Key":"xxxxx","Account":"xxxxx","Cointype":"xxxx","GroupId":"xxxx","Nonce":"xxxx","ThresHold":"xxxx","Mode":"xxxx","TimeStamp":"xxxxx"}
],

"Error":"",

"Status":"Success",

"Tip":""
}

}

==========================================================================

4.  dcrm_acceptReqAddr(raw string) string  ////

'raw' is a special transaction that agrees to reqaddr after signing, the data format is:

{
"TxType":"ACCEPTREQADDR",
"Key":"XXX",
"Accept":"XXX",
"TimeStamp":"XXX"
}

key is the key of the application address to be agreed
accept is AGREE or DISAGREE

返回值为成功或失败等的信息。


==========================================================================

5.  dcrm_getAccounts(geter_acc,mode string)  string   //新增时间措

geter_acc is the login user account corresponding to the node calling the rpc

The return value is the set of all the account addresses participating in the calculation of the user account in the specified mode, the format is:
{
"groupid1":[ {"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"},{"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"},......{"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"} ]
"groupid2":[ {"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"},{"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"},......{"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"} ]
.....
"groupidn":[ {"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"},{"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"},......{"PubKey":"xxx","ThresHold":"xxx","TimeStamp":"xxxx"} ]
}

==========================================================================

6.  dcrm_getAccountsBalance(pubkey string,geter_acc string) string

Pubkey is a co-managed account.
geter_acc is the login user account corresponding to the node calling the rpc.
The return value is the balance of each currency under the condominium account.

==========================================================================

7.  dcrm_getReqAddrStatus(key string) string

The returned data is： {"Status":"xxx","PubKey":"xxx","Tip":"xxx","Error":"xxx","AllReply":"xxx","TimeStamp":"xxx"}

where AllReply is the answer to whether all nodes in the group agree with req addr or not，in format {} or {"Enode": "xxx1","Status": "Agree","Timestamp": "xxxx","Initiator":"0"}

========================================================================


8.  dcrm_getBalance(account string,cointype string,dcrmaddr string) string

account is the fusion account of the initiator, empty if not exists
dcrmaddr is the dcrm from address of lockout, empty if not exists

The return value is the balance of the corresponding currency of the dcrm address.

==========================================================================

9. dcrm_sign(raw string) string
'raw' is a special transaction of sign after signing. The nonce of the transaction is obtained through the dcrm_getSignNonce function. The data format is: 

{
"TxType":"SIGN",
"PubKey":"XXX",
"MsgHash":"XXX",
"MsgContext":"XXX",
"Keytype":"XXX",
"GroupId":"XXX",
"ThresHold":"XXX",
"Mode":"XXX",
"TimeStamp":"XXX"
}

pubkey is the dcrm public key
MsgHash is the hash to be signed
MsgContext is the corresponding unsigned transaction context information.
The value of keytype is "ECDSA" or "ED25519"
threshold is the threshold value, such as 3/3 or 2/3.
timestamp: The time when the user initiated this sign.

The return value is rsv

=========================================================================

10. dcrm_acceptSign(raw string) string

'raw' is a special transaction that agrees to sign after signing, the data format is:

{
"TxType":"ACCEPTSIGN",
"Key":"XXX",
"Accept":"XXX",
"TimeStamp":"XXX"
}

key is the key of the sign to be agreed
accept is AGREE/DISAGREE

The return value is information such as success or failure.

===========================================================================

11. dcrm_getSignNonce(account string) string

account is the fusion account of the initiator.

The return value is the nonce value of the sign of the fusuon account.

=========================================================================

12. dcrm_getCurNodeSignInfo(geter_acc string) string

geter_acc is the login user account corresponding to the node calling the rpc

The return value is the information of the unprocessed sign in the current rpc node, the format is:
{

"jsonrpc":"2.0",

"id":67,

"result":
{

"Data":
[
{"Key":"xxxxx","Account":"xxxxx","PubKey":"xxxx","MsgHash":"xxxx","MsgContext":"xxxx","KeyType":"xxxx","GroupId":"xxxx","Nonce":"xxxxx","ThresHold":"xxxx","Mode":"xxxx","TimeStamp":"xxxxx"},{"Key":"xxxxx","Account":"xxxxx","PubKey":"xxxx","MsgHash":"xxxx","MsgContext":"xxxx","KeyType":"xxxx","GroupId":"xxxx","Nonce":"xxxxx","ThresHold":"xxxx","Mode":"xxxx","TimeStamp":"xxxxx"}
],

"Error":"",

"Status":"Success",

"Tip":""
}

}
=======================================================================

13. dcrm_getSignStatus(key string) string

The returned data is： {"Status":"xxx","Rsv":"xxx","Tip":"xxx","Error":"xxx","AllReply":"xxx","TimeStamp":"xxx"}

where AllReply is the answer to whether all nodes in the group agree to sign or not，in form {} or {"Enode": "xxx1","Status": "Agree","Timestamp": "xxxx","Initiator":"0"}

======================================================================

14. dcrm_reShare(raw string) string
'raw' is a special transaction of reshare after signing, the data format is:  

{
"TxType":"RESHARE",
"PubKey":"XXX",
"GroupId":"XXX",
"TSGroupId":"XXX",
"ThresHold":"XXX",
"Account":"XXX",
"Mode":"XXX",
"Sigs":"Sig1 | Sig2 | ... | SigN"   //用|分隔
"TimeStamp":"XXX"
}

pubkey is the dcrm public key
groupid is the id of the group to be reshared.
tsgroupid is the group id composed of group members who have private key fragments selected for reshare. It is a subgroup of groupid. The number of its members must be greater than or equal to the threshold and cannot be a node that has lost private key fragments.
threshold is the threshold value, such as 3/3 or 2/3.
mode: The mode value when generating the pubkey, "0" condominium mode, "1" personal mode.
account: The user account of the initiator that generated the pubkey.

Sig1 --- SigN: The enode of N administrators who jointly apply for a shared account will generate a signature sigN from their respective accounts (empty when mode = 1).
The format of enode is pubkey@IP:PORT, and the signature object of sigN is enode's pubkey
sigN = "pubkey@IP:PORT" + hex.EncodeToString(crypto.Sign(crypto.Keccak256(pubkey), privateKey))

timestamp:time when the user initiate this sign.

The return value is the key of this reshare.

=====================================================================

15. dcrm_acceptReShare(raw string) string

'raw' is a special transaction that agrees to reshare after signing, and the data format is:

{
"TxType":"ACCEPTRESHARE",
"Key":"XXX",
"Accept":"XXX",
"TimeStamp":"XXX"
}

key is the key of the reshare to be agreed
accept is AGREE/DISAGREE

The return value is information such as success or failure.

====================================================================

16. dcrm_getCurNodeReShareInfo() string

The return value is the unprocessed reshare information in the current rpc node, the format is:
{

"jsonrpc":"2.0",

"id":67,

"result":
{

"Data":
[
{"Key":"xxxxx","Pubkey":"xxxx","GroupId":"xxxx","TSGroupId":"xxxx","ThresHold":"xxxx","Account":"xxxx","Mode":"xxxx","TimeStamp":"xxxxx"},
{"Key":"xxxxx","Pubkey":"xxxx","GroupId":"xxxx","TSGroupId":"xxxx","ThresHold":"xxxx","Account":"xxxx","Mode":"xxxx","TimeStamp":"xxxxx"}
],

"Error":"",

"Status":"Success",

"Tip":""
}

}
=======================================================================

17. dcrm_getReShareStatus(key string) string

The returned data is： {"Status":"xxx","Pubkey":"xxx","Tip":"xxx","Error":"xxx","AllReply":"xxx","TimeStamp":"xxx"}

where, AllReply is the answer of whether all nodes in the group agree to sign or not, the format is {} or {"Enode": "xxx1","Status": "Agree","Timestamp": "xxxx","Initiator":"0"}