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
    <td>{<br>
  "public_key": "there must be a public key in the format DER in base64",<br>
  "pow": "proof of work string (see description below)",<br>
  "timestamp": "current time in unixtime format"<br>
}<br><br>

Parameter pow may be optional in testnet.

</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>{<br>
  "txid": "transaction identifier",<br>
  "pkey": "public key"<br>
}</td>
  </tr>
</table>

Registering a wallet, in terms of blockchain - this is a special type of transaction. Upon successful completion of the request, the txid field of the response contains the transaction identifier. By this identifier, you can find out whether the transaction is included in the block (`/api/tx/status/{txid}`, see the chapter on transactions). Since the transaction is included in the purse block registered. The response is: `{"res":{"ok":true,"res":"AA100000006710892607"},"ok":true}`

![image9](https://github.com/thepower/api_doc/blob/master/wiki/raw/image09.png)

### How to compute the pow parameter

You should use the following string as the Pow parameter: `invite_code timestamp nonce`.

 * invite_code - invite code or empty string
 * timestamp - the same number as transaction timestamp
 * nonce - any string or number

Parameters in string are divided by spaces.

You should iterate the nonce parameter. At the final step you need to have a string which has at least $difficulty leading zero bits of sha512 hash.
