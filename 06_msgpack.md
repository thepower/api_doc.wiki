## 6. MsgPack

Specification of the message pack format can be found here: [https://github.com/msgpack/msgpack/blob/master/spec.md](https://github.com/msgpack/msgpack/blob/master/spec.md)

There are libraries written in the most common languages. You can download libraries from the official site: [ https://msgpack.org/](https://msgpack.org/)

The following table provides information on how different types of data are encoded in the message pack.

<table>
  <tr>
    <td>format name</td>
    <td>first byte (in binary)</td>
    <td>first byte (in hex)</td>
  </tr>
  <tr>
    <td>positive fixint</td>
    <td><code>0xxxxxxx</code></td>
    <td>0x00 - 0x7f</td>
  </tr>
  <tr>
    <td>fixmap</td>
    <td><code>1000xxxx</code></td>
    <td>0x80 - 0x8f</td>
  </tr>
  <tr>
    <td>fixarray</td>
    <td><code>1001xxxx</code></td>
    <td>0x90 - 0x9f</td>
  </tr>
  <tr>
    <td>fixstr</td>
    <td><code>101xxxxx</code></td>
    <td>0xa0 - 0xbf</td>
  </tr>
  <tr>
    <td>nil</td>
    <td><code>11000000</code></td>
    <td>0xc0</td>
  </tr>
  <tr>
    <td>(never used)</td>
    <td><code>11000001</code></td>
    <td>0xc1</td>
  </tr>
  <tr>
    <td>false</td>
    <td><code>11000010</code></td>
    <td>0xc2</td>
  </tr>
  <tr>
    <td>true</td>
    <td><code>11000011</code></td>
    <td>0xc3</td>
  </tr>
  <tr>
    <td>bin 8</td>
    <td><code>11000100</code></td>
    <td>0xc4</td>
  </tr>
  <tr>
    <td>bin 16</td>
    <td><code>11000101</code></td>
    <td>0xc5</td>
  </tr>
  <tr>
    <td>bin 32</td>
    <td><code>11000110</code></td>
    <td>0xc6</td>
  </tr>
  <tr>
    <td>ext 8</td>
    <td><code>11000111</code></td>
    <td>0xc7</td>
  </tr>
  <tr>
    <td>ext 16</td>
    <td><code>11001000</code></td>
    <td>0xc8</td>
  </tr>
  <tr>
    <td>ext 32</td>
    <td><code>11001001</code></td>
    <td>0xc9</td>
  </tr>
  <tr>
    <td>float 32</td>
    <td><code>11001010</code></td>
    <td>0xca</td>
  </tr>
  <tr>
    <td>float 64</td>
    <td><code>11001011</code></td>
    <td>0xcb</td>
  </tr>
  <tr>
    <td>uint 8</td>
    <td><code>11001100</code></td>
    <td>0xcc</td>
  </tr>
  <tr>
    <td>uint 16</td>
    <td><code>11001101</code></td>
    <td>0xcd</td>
  </tr>
  <tr>
    <td>uint 32</td>
    <td><code>11001110</code></td>
    <td>0xce</td>
  </tr>
  <tr>
    <td>uint 64</td>
    <td><code>11001111</code></td>
    <td>0xcf</td>
  </tr>
  <tr>
    <td>int 8</td>
    <td><code>11010000</code></td>
    <td>0xd0</td>
  </tr>
  <tr>
    <td>int 16</td>
    <td><code>11010001</code></td>
    <td>0xd1</td>
  </tr>
  <tr>
    <td>int 32</td>
    <td><code>11010010</code></td>
    <td>0xd2</td>
  </tr>
  <tr>
    <td>int 64</td>
    <td><code>11010011</code></td>
    <td>0xd3</td>
  </tr>
  <tr>
    <td>fixext 1</td>
    <td><code>11010100</code></td>
    <td>0xd4</td>
  </tr>
  <tr>
    <td>fixext 2</td>
    <td><code>11010101</code></td>
    <td>0xd5</td>
  </tr>
  <tr>
    <td>fixext 4</td>
    <td><code>11010110</code></td>
    <td>0xd6</td>
  </tr>
  <tr>
    <td>fixext 8</td>
    <td><code>11010111</code></td>
    <td>0xd7</td>
  </tr>
  <tr>
    <td>fixext 16</td>
    <td><code>11011000</code></td>
    <td>0xd8</td>
  </tr>
  <tr>
    <td>str 8</td>
    <td><code>11011001</code></td>
    <td>0xd9</td>
  </tr>
  <tr>
    <td>str 16</td>
    <td><code>11011010</code></td>
    <td>0xda</td>
  </tr>
  <tr>
    <td>str 32</td>
    <td><code>11011011</code></td>
    <td>0xdb</td>
  </tr>
  <tr>
    <td>array 16</td>
    <td><code>11011100</code></td>
    <td>0xdc</td>
  </tr>
  <tr>
    <td>array 32</td>
    <td><code>11011101</code></td>
    <td>0xdd</td>
  </tr>
  <tr>
    <td>map 16</td>
    <td><code>11011110</code></td>
    <td>0xde</td>
  </tr>
  <tr>
    <td>map 32</td>
    <td><code>11011111</code></td>
    <td>0xdf</td>
  </tr>
  <tr>
    <td>negative fixint</td>
    <td><code>111xxxxx</code></td>
    <td>0xe0 - 0xff</td>
  </tr>
</table>
