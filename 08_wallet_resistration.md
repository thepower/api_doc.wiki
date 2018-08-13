## 8. Wallet registration

<table>
  <tr>
    <td>Title</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>url request</td>
    <td>/api/register</td>
  </tr>
  <tr>
    <td>Request type</td>
    <td>POST</td>
  </tr>
  <tr>
    <td>input parameters</td>
    <td>{"public_key": "there must be a public key in the format DER in base64"}</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>{
  "txid": “ transaction identifier”,
  “pkey”: “public key”
}</td>
  </tr>
</table>

Registering a wallet, in terms of blockchain - this is a special type of transaction. Upon successful completion of the request, the txid field of the response contains the transaction identifier. By this identifier, you can find out whether the transaction is included in the block (`/api/tx/status/{txid}`, see the chapter on transactions). Since the transaction is included in the purse block registered. The response is: `{"res":{"ok":true,"res":"AA100000006710892607"},"ok":true}`

![image9](https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image09.png)
