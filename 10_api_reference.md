## 10. API reference

<table>
  <tr>
    <td>Url</td>
    <td>Description </td>
  </tr>
  <tr>
    <td>/status</td>
    <td>Purpose: through this API you can find out your ip address.
Request type: GET
Response:
client (string): ip client address
Example of use: <img src="https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image10.png" alt="image10">
</td>
  </tr>
  <tr>
    <td>/node/status</td>
    <td>Purpose: the current status of the addressed node
Request type: GET
Response:
status (object): An object with a report on the current work of the node

Fields of the object status:
blockchain (object):
nodeid (string): node identifier
public_key (string): public node key
sync_peers (array of strings): identifiers of neighboring nodes with which communication is established
ver (string): node software version

Example of use: <img src="https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image11.png" alt="image11">
</td>
  </tr>
  <tr>
    <td>/where/{address}</td>
    <td>Purpose: the definition of chain belonging to address
{address} (string): the address of the wallet in a textual or binary representation in the form of hex.
Response:
chain (integer): the number of the  wallet related chain
address (string): the address converted to a binary representation
txtaddress (string): the address converted to a text representation
Example of use: <img src="https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image12.png" alt="image12">
</td>
  </tr>
  <tr>
    <td>/address/{address}</td>
    <td>Purpose: information about a wallet  with a given address
Request type: GET
Input parameters:
{address} (string): the address of the wallet  in a text or binary representation in the form of hex.
Response:
info (object): An object with information about the current state of the wallet.
address (string): the address converted to a binary representation
txtaddress (string): the address converted to a text representation

Fields of the info:
amount (object): an object with the balances of this wallet in different currencies. If no operations have been performed, it may be empty
lastblk (string): the hash of the block in which the last transaction made changes in this wallet, i.e. this is a link to its'  last change
preblk (string): hash of the previous block there the transaction that changed this wallet happened, ie. this is a link to the penultimate change of this wallet
pubkey (string): public wallet key in DER format
seq (integer): seq of the last successful transaction. In a new transaction, seq must be strictly greater than this number
t (integer): the time of the last transaction that made changes to this wallet (the time of the last transaction with the purse). Time in microseconds.

Example of use: <img src="https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image13.png" alt="image13">
</td>
  </tr>
  <tr>
    <td>/blockinfo/{hash}</td>
    <td>Purpose: information about the block without transactions
Request type: GET
Input parameters:
{hash} (string): the hash of the block for which display information is needed or the word last (last block)
Response:
Information about the assignment of fields is presented in the chapter "Operations with blocks"

Example of use: <img src="https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image14.png" alt="image14">

</td>
  </tr>
  <tr>
    <td>/block/{hash}</td>
    <td>Purpose: information about the block
Request type: GET
Input parameters:
{hash} (string): the hash of the block for which display information is needed or the word last (last block)
Response:
Information about the assignment of fields is presented in the chapter "Operations with blocks"

Example of use: <img src="https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image15.png" alt="image15">
</td>
  </tr>
  <tr>
    <td>/settings</td>
    <td>Purpose: parameters of the current chain
Request type: GET
Response:
Information about the structure and purpose of the fields will change</td>
  </tr>
  <tr>
    <td>/register</td>
    <td>Purpose: registration of a new wallet
Request type: POST
Input parameters:
public_key (string): public wallet key in DER encoding (how to generate a pair of keys using openssl and convert them to DER format is described in the chapter on Cryptography).
Response:
txid (string): the transaction identifier after which the wallet will be created in the next block
Example of use: <img src="https://git.thepower.io/thepower/api_doc_v1/raw/branch/master/wiki/raw/image16.png" alt="image16">
</td>
  </tr>
</table>

