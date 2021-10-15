1. Build a group of node 1,2,3,4,5 and get the group id

./gsmpc-client -cmd SetGroup -url http://47.92.168.85:7712 -ts 3/5 -node http://47.92.168.85:7712 -node http://104.210.49.28:7714 -node http://212.129.146.143:7715 -node http://54.183.139.201:7716 -node http://47.56.150.104:7717


2. Obtain the signed enode of 1, 2, 3, 4, 5 respectively

./gsmpc-client -cmd EnodeSig -url http://47.92.168.85:7712 --keystore ./UTC-2V --passwdfile ./xxxx1

./gsmpc-client -cmd EnodeSig -url http://104.210.49.28:7714 --keystore ./UTC-4V --passwdfile ./xxxx2

./gsmpc-client -cmd EnodeSig -url http://212.129.146.143:7715 --keystore ./UTC-5V --passwdfile ./xxxx3

./gsmpc-client -cmd EnodeSig -url http://54.183.139.201:7716 --keystore ./UTC-6V --passwdfile ./xxxx4

./gsmpc-client -cmd EnodeSig -url http://47.56.150.104:7717 --keystore ./UTC-7V --passwdfile ./xxxx5


3. To apply for the co-management mode pubkey, use the -sig parameter plus the signature enode of 1, 2, 3, 4, 5, and the -gid parameter uses the group id of 1, 2, 3, 4, 5

./gsmpc-client -cmd REQSMPCADDR --keystore ./UTC-2V --passwdfile ./xxxx1 -ts 3/5 -gid 2380de3bfcc0605ab48caa3279e723f687b9c70426354de77f75b8165a6e3d75e973d7073053f0cf037b1d4e5e816a19bf8e1aa41935c61a2c8395527275679a -mode 0 -url http://47.92.168.85:7712 -sig enode://6c5e94b2e125fe24b78502cb9e377b06f1b3b2b6f707225c2e00d7c6512eee2bb4d4abf78801b423587c9d0d712422fe4c6eb99356f2bdd8cd258d72b3170752@47.92.168.85:372120x1e9bed91163de5e98813e45fc4836a173c74e5013b4fdb21a53c95a97aa8fea35603a52e6bc70c82421911d548bb239a6daf0d3f7c921a9bc27de9815df7bb1a01 -sig enode://8bc59de222b11f468586b68a6b1caa85e1077a53e1e3145afbaa4de40daa66714d855ee73cdbec22706976ece49535296c15a971185b143adeca0473ed5d7b9d@104.210.49.28:372140xb86f5d0189630fae5bb480d9d66679d446399d968da9463b83ee9eb43df674a430dbf4f6cb0b1d0abf98f4f8e9ae16a1f78065a6f24f983e7802b4c9b5f3495401 -sig enode://9c60f8bd5f8273635f611b426881c3c9e9836cce68656c281a7c72415f36fdd17f13a740043eca695c71522151529ae18652d65ca1c6464679a8b4dd8657a717@212.129.146.143:372150x7d13c75a2764d7c1e17007809c6db1da6885fd2cf7e12a53ac628c8084126f23052eb60117d155a52df6c762cd7d14ef14d727fdab1b40668e29f945f4be936701 -sig enode://a9dba6c62d1a24da4176eb0c7b4387d79e2278a6885b7729f8ddae817c03e1aa70f91398728e6e57ecc00ba02a3d58cc5d894f3086c52fff23ff5a0503c99fe1@54.183.139.201:372160x88bfe9db9dafc8cc46b2c497608c21df1e0b7b1e00b1457d990e8a9e0ff247f00fe236f1a3c1bc8eb9e46dcbe4d7f57a1cc86158163c03cce30ec664e397f04501 -sig enode://efb7245392d66fcf84e4af2a8cd1dc7d7e3a4575fc76b0a476f912c14047a6f793d0cbc6277bc5cf74ebad873a735b33c11a8b47ff24bcf5dd3e3c4f8f09b027@47.56.150.104:372170x9db5091b823398104aa0ca7e4497c12e88eb172dc47dc852a744fb3eae5d6d115b0b92eafc833bed44d2f615cfe49f5f6e72e130ed831429551a97aab9feee9301


4. Node 1, 2, 3, 4, 5 agree to apply for the co-management mode pubkey, the -key parameter is the key of the application address

./gsmpc-client -cmd ACCEPTREQADDR  -url http://47.92.168.85:7712 --keystore ./UTC-2V --passwdfile ./xxxx1 -key 0x9d2eec64e42aa551a0cc58f0d7b7ff9cf861ed0c4d3fd1007b7a09898ed2ea3f

./gsmpc-client -cmd ACCEPTREQADDR  -url http://104.210.49.28:7714 --keystore ./UTC-4V --passwdfile ./xxxx2 -key 0x9d2eec64e42aa551a0cc58f0d7b7ff9cf861ed0c4d3fd1007b7a09898ed2ea3f

./gsmpc-client -cmd ACCEPTREQADDR  -url http://212.129.146.143:7715 --keystore ./UTC-5V --passwdfile ./xxxx3 -key 0x9d2eec64e42aa551a0cc58f0d7b7ff9cf861ed0c4d3fd1007b7a09898ed2ea3f

./gsmpc-client -cmd ACCEPTREQADDR  -url http://54.183.139.201:7716 --keystore ./UTC-6V --passwdfile ./xxxx4 -key 0x9d2eec64e42aa551a0cc58f0d7b7ff9cf861ed0c4d3fd1007b7a09898ed2ea3f

./gsmpc-client -cmd ACCEPTREQADDR  -url http://47.56.150.104:7717 --keystore ./UTC-7V --passwdfile ./xxxx5 -key 0x9d2eec64e42aa551a0cc58f0d7b7ff9cf861ed0c4d3fd1007b7a09898ed2ea3f


5. Obtain the pubkey according to the key of the application address

curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"dcrm_getReqAddrStatus","params":["0x9d2eec64e42aa551a0cc58f0d7b7ff9cf861ed0c4d3fd1007b7a09898ed2ea3f"],"id":67}' http://127.0.0.1:5871


6. Delete data such as 5.（Assuming that the enodeId of 5 is XXX, then find the dcrmdbXXX and skXXX folders in /root/.Anyswap-MPCNode/dcrmdata/ or the path specified by datadir and delete them）


7。 Now node 5 is to be replaced with node 6, and node 1, 2, 3 (the threshold is 3/5) is going to be used for the first three rounds of reshare, so the group id of 12346 and the subgroup id of 1, 2, 3 are obtained. (1, 2, 3 are the first, second and third parameters in turn... and so on), the smpc_reshareGroup function parameter should specify the enodeId of the 5 nodes in the group

./bin/cmd/gsmpc-client -cmd SetGroup -url http://127.0.0.1:5871 -ts 3/5 -node http://127.0.0.1:5871 -node http://127.0.0.1:5872 -node http://127.0.0.1:5873 -node http://127.0.0.1:5874 -node http://127.0.0.1:5876


curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"smpc_reshareGroup","params":["3/5", ["enode://b09164962e543bf450d14b7cd75be26c04b972be3a21efbfc1c755e7afba1b2f357e8564fc512ffe800fce3ac2bff7eff7e9641c40700f74fae12b4c35fb200f@127.0.0.1:5871","enode://851b80b7fab4dd829cc96a4cc3f48618e72ee0d7d241136b20853636a99fa17b708c8ef988ba9b2bc9d887b5ca30eb22589b5d76064eeeb459f0f2a17fcfdbcb@127.0.0.1:5872","enode://42dd79aa38dc7329af9c27578ce447496b844ceae0e95878b9577fc29b157ade4d0e7052071c9c25f70238bec091a1793d02e4b94bd2d9836c855fbb007d0712@127.0.0.1:5873","enode://8ec627b2369b828426b10decfe42d3b3f4158970aeb337fcd1e6347e0de45d11f8f0288fb32f01b45a6c3e95389639c5ed657e617b93e848b3a8533f7ff6c19b@127.0.0.1:5874","enode://dfc1a09104d63734ddbb8a7a5e2d7b73888767bb4f4b596b12e3f9603b32bc3b04afaaceb28b8fdb0fa126a5422b9fc4b1c6de69e331d6d3c882cab5465505b1@127.0.0.1:5876"]],"id":67}' http://127.0.0.1:5871



8. Obtain the signed enode of 1, 2, 3, 4, 6 respectively

./gsmpc-client -cmd EnodeSig -url http://47.92.168.85:7712 --keystore ./UTC-2V --passwdfile ./xxxx1

./gsmpc-client -cmd EnodeSig -url http://104.210.49.28:7714 --keystore ./UTC-4V --passwdfile ./xxxx2

./gsmpc-client -cmd EnodeSig -url http://212.129.146.143:7715 --keystore ./UTC-5V --passwdfile ./xxxx3

./gsmpc-client -cmd EnodeSig -url http://54.183.139.201:7716 --keystore ./UTC-6V --passwdfile ./xxxx4

./gsmpc-client -cmd EnodeSig -url http://47.56.151.105:7718 --keystore ./UTC-8V --passwdfile ./xxxx6     //Here you can change to a new user account, not necessarily the same user account as node5


9. To execute reshare, the keystore must be specified, and the keystore must be the same as the initiator keystore when applying for the shared management mode pubkey. The -sig parameter must be added with the signature enode of 1, 2, 3, 4, 6, and the mode must be specified. This mode is the same as the mode when applying for the shared management mode pubkey. Need to be consistent. -gid is the group id of 1, 2, 3, 4, 6, -tsgid is the subgroup id of 1, 2, 3, and -pubkey is the pubkey to be reshared. -pkey is the private key value in the node key file of the node that initiated the reshare.

./bin/cmd/gsmpc-client -cmd RESHARE  -url http://47.92.168.85:7712 --keystore ./UTC-2V --passwdfile ./xxxx1 -ts 3/5 -gid e38b3cf6b7304bb161b2631ed07b370b1c1783773f668b168703c17fe3846835341380706b31236e39eea2995f1a715fba4ab5cb89ec639a48031c6d8292381b -tsgid ff236d457ccc2a8c474871f7c4129a8d24b13160bc74d824b5027d762dd5c6f6218e53af8c47a82d4cd03f736f44b3a0153067ba2fa189225578aba80f052cdf -pkey f890dcb995db0c89e1d7c2c1f6506c9dbe7e61e1be0987838024f63c89e80676 -pubkey 04e7d9c1d7a2e1354d8f0f0b9dc99ecbf7a7a040067d93fe54455c793b1a9bf0c23e6802ef5f6c40afa675833eb25ea125603d0af58ca702145dbecdebcc263141 -mode 0 -sig enode://b09164962e543bf450d14b7cd75be26c04b972be3a21efbfc1c755e7afba1b2f357e8564fc512ffe800fce3ac2bff7eff7e9641c40700f74fae12b4c35fb200f@127.0.0.1:485410xe9530ac1685d98a36845b514255431f64264d4b68a4d4cca61f96e8a715dddae023c526affc3550b8b0c6a1988db43092abb3fc3e1fb42e2a78262c7edf215a600 -sig enode://851b80b7fab4dd829cc96a4cc3f48618e72ee0d7d241136b20853636a99fa17b708c8ef988ba9b2bc9d887b5ca30eb22589b5d76064eeeb459f0f2a17fcfdbcb@127.0.0.1:485420x946861da00e3f7f937de446577fca83c4d8b8a5a1f23ebc4f8dcd8a8724ebb62729eca4a3afe9c3a6a6e17bf3cfec4d06d9f329fa7542998637697e0717d807d00 -sig enode://42dd79aa38dc7329af9c27578ce447496b844ceae0e95878b9577fc29b157ade4d0e7052071c9c25f70238bec091a1793d02e4b94bd2d9836c855fbb007d0712@127.0.0.1:485430xc835187906f5a9ed4c3e65b6cf1597abe1b76e6494aacac33b658d648968056f470fe18071b69b8ca699b5bdfe462aeff1ffea1eac8379b904ba106f5b23a59601 -sig enode://8ec627b2369b828426b10decfe42d3b3f4158970aeb337fcd1e6347e0de45d11f8f0288fb32f01b45a6c3e95389639c5ed657e617b93e848b3a8533f7ff6c19b@127.0.0.1:485440xb5bb3fbc034ac29f8cd594322c82cb714b7c850adc808211bab5d23518e60b6a0fcda9e8f2a4d2685a11ce9af47841eef51efc07d845bdade7455d08403a317801 -sig enode://dfc1a09104d63734ddbb8a7a5e2d7b73888767bb4f4b596b12e3f9603b32bc3b04afaaceb28b8fdb0fa126a5422b9fc4b1c6de69e331d6d3c882cab5465505b1@127.0.0.1:485460x2f732f059e441afc73634a0274b42ed8d813c9faaddf6cc5933454b9cc9b083747486d22c8c14ac70b47271ef89371e8a0678a849aa5d8fa0457081f165eb85700

10. 1, 2, 3, 4, 6 agree to reshare respectively, -pkey is the private key value in the node key file of the current node.

./bin/cmd/gsmpc-client -cmd ACCEPTRESHARE  -url http://47.92.168.85:7712 -pkey f890dcb995db0c89e1d7c2c1f6506c9dbe7e61e1be0987838024f63c89e80676 

./bin/cmd/gsmpc-client -cmd ACCEPTRESHARE  -url http://104.210.49.28:7714 -pkey 136a5947d826620eab2ba834f555b1328f8c6c6c00a2287fa0661f9175c7ca0b

./bin/cmd/gsmpc-client -cmd ACCEPTRESHARE  -url http://212.129.146.143:7715 -pkey a4b1cc38b7984a7ec9ec886ca8690f65c403c35974516c219820f7c93a08d4c0

./bin/cmd/gsmpc-client -cmd ACCEPTRESHARE  -url http://54.183.139.201:7716 -pkey a6ee042f106cdde5c916095946d83abeb03b174b5e319ab83cfdea9ea22f58e8

./bin/cmd/gsmpc-client -cmd ACCEPTRESHARE  -url http://47.56.151.105:7718 -pkey 2a60fd8358a69b92c2ca7e7edf37c6e34588e3d698867d57b0f0e1ac6740a9cc


11. Obtain the gsmpc address according to pubkey

curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"smpc_getAccountsBalance","params":["045c5e3e324c7ede2563a8a7b503dc5a3697c2bc81e84c1bbc11fc314ece835857304c3a2aa513e838e204fdc087810b4e77270fae19523cc1d7512f7ec19bf50b","0x0301fb475431b605670a1b938373ec05a6c7a164"],"id":67}' http://139.196.26.212:7711


curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"dcrm_getAccountsBalance","params":["046562672f3140f444b13cd1fe6492b87ea44b27e98ae59006942299e02bbda3c64aba77c4028196f9cdf33874c3b2695507cd42bbad87170d51ad74b85fba12a2","0x0301fb475431b605670a1b938373ec05a6c7a164"],"id":67}' http://139.196.26.212:7711



./gsmpc-client -cmd SIGN -ts 3/5 --keystore ./UTC-2V --passwdfile ./xxxx1 -gid aa8bc205d12725f1addef022a698b9bab0b99c9a471ec4a4ff3031ae075e4c33ea4f4021686b064bcf19868dd60079f8ec20b035701b57faa0ee299e6c02dbd2 -mode 0 -url http://47.92.168.85:7712 --keytype EC256K1 -pubkey 048419ecbee638f99aa69edfd03fe8794482a0379e7c5ab3e1c078b2281caa5da5a82c3edcb606a2fc90c708240345c9b05b7619781bd28e5e5becdddbd9e1df85 -msghash 0x90e032be062dd0dc689fa23df8c044936a2478cb602b292c7397354238a67d88  -msgcontext '{"swapInfo":{"swapid":"0x4f62545cdd05cc346c75bb42f685a18a02621e91512e0806eac528d0b2f6aa5f","swaptype":1,"bind":"0x0520e8e5e08169c4dbc1580dc9bf56638532773a","identifier":"ssUSDT2FSN"},"extra":{"ethExtra":{"gas":90000,"gasPrice":1000000000,"nonce":1}}}'



./gsmpc-client -cmd ACCEPTSIGN  -url http://47.92.168.85:7712 -keystore ./UTC-2V --passwdfile ./xxxx1

./gsmpc-client -cmd ACCEPTSIGN  -url http://104.210.49.28:7714 --keystore ./UTC-4V --passwdfile ./xxxx2

./gsmpc-client -cmd ACCEPTSIGN  -url http://212.129.146.143:7715 --keystore ./UTC-5V --passwd --passwdfile ./xxxx3

./gsmpc-client -cmd ACCEPTSIGN  -url http://54.183.139.201:7716 --keystore ./UTC-6V --passwd --passwdfile ./xxxx4

./gsmpc-client -cmd ACCEPTSIGN  -url http://47.56.151.105:7718 --keystore ./UTC-8V --passwdfile ./xxxx6