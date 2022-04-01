
    <div class="content">
      
<h1 id="rpc-wallet-curl-examples">RPC Wallet curl examples</h1>

<ul id="markdown-toc">
  <li><a href="#reset" id="markdown-toc-reset">reset</a></li>
  <li><a href="#save" id="markdown-toc-save">save</a></li>
  <li><a href="#getviewkey" id="markdown-toc-getviewkey">getViewKey</a></li>
  <li><a href="#getspendkeys" id="markdown-toc-getspendkeys">getSpendKeys</a></li>
  <li><a href="#getstatus" id="markdown-toc-getstatus">getStatus</a></li>
  <li><a href="#getaddresses" id="markdown-toc-getaddresses">getAddresses</a></li>
  <li><a href="#createaddress" id="markdown-toc-createaddress">createAddress</a></li>
  <li><a href="#deleteaddress" id="markdown-toc-deleteaddress">deleteAddress</a></li>
  <li><a href="#getbalance" id="markdown-toc-getbalance">getBalance</a></li>
  <li><a href="#getblockhashes" id="markdown-toc-getblockhashes">getBlockHashes</a></li>
  <li><a href="#gettransactionhashes" id="markdown-toc-gettransactionhashes">getTransactionHashes</a></li>
  <li><a href="#gettransactions" id="markdown-toc-gettransactions">getTransactions</a></li>
  <li><a href="#getunconfirmedtransactionhashes" id="markdown-toc-getunconfirmedtransactionhashes">getUnconfirmedTransactionHashes</a></li>
  <li><a href="#gettransaction" id="markdown-toc-gettransaction">getTransaction</a></li>
  <li><a href="#sendtransaction" id="markdown-toc-sendtransaction">sendTransaction</a></li>
  <li><a href="#getunspendouts" id="markdown-toc-getunspendouts">getUnspendOuts</a></li>
</ul>

<h2 id="reset">reset</h2>

<h3 id="no-parameters">no parameters</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {},"jsonrpc": "2.0", "id": "test","method":"reset"}' http://localhost:8070/json_rpc
</pre>

<h3 id="viewsecretkey">viewSecretKey</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"viewSecretKey": "4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907"},"jsonrpc": "2.0", "id": "test","method":"reset"}' http://localhost:8070/json_rpc
</pre>

<h2 id="save">save</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {},"jsonrpc": "2.0", "id": "test","method":"save"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getviewkey">getViewKey</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {},"jsonrpc": "2.0", "id": "test","method":"getViewKey"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getspendkeys">getSpendKeys</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"address": "D5dLTBqbemtTFkM9HptxaEgx844trQP2kXk4BfobTYS2J4njZxsQP4nDSeHBf2cGGDWLejg1xaAnKFAAvGTs9rmnVZsmqio"} ,"jsonrpc": "2.0", "id": "test","method":"getSpendKeys"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getstatus">getStatus</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {},"jsonrpc": "2.0", "id": "test","method":"getStatus"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getaddresses">getAddresses</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {},"jsonrpc": "2.0", "id": "test","method":"getAddresses"}' http://localhost:8070/json_rpc
</pre>

<h2 id="createaddress">createAddress</h2>

<h3 id="no-parameter">no parameter</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {},"jsonrpc": "2.0", "id": "test","method":"createAddress"}' http://localhost:8070/json_rpc
</pre>

<h3 id="secretspendkey">secretSpendKey</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"spendSecretKey": "7d2ba46048a75235cc260913d4fd85769bc02203583bfdc795bae996ff314421"},"jsonrpc": "2.0", "id": "test","method":"createAddress"}' http://localhost:8070/json_rpc
</pre>

<h3 id="spendpublickey">spendPublicKey</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"spendPublicKey": "5c4da91676f4906575d03345aa3c822fadcbea432f2fd23701e2b466b73d0dec"},"jsonrpc": "2.0", "id": "test","method":"createAddress"}' http://localhost:8070/json_rpc
</pre>

<h2 id="deleteaddress">deleteAddress</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"address": "D4vADauhf7NBYTQ8AoKyByQxJ2g44uiZrLHc1j1iDTccEtTxJdK2pyxDSeHBf2cGGDWLejg1xaAnKFAAvGTs9rmnVZvQLJe"} ,"jsonrpc": "2.0", "id": "test","method":"deleteAddress"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getbalance">getBalance</h2>

<h3 id="no-parameter-1">no parameter</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {},"jsonrpc": "2.0", "id": "test","method":"getBalance"}' http://localhost:8070/json_rpc
</pre>

<h3 id="address">address</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"address": "D8ExoFUt2nU961ytoh3YGHb1wF5UoszHmEDjzoPvipdPHz5geH6SPZoddLoNAN5iSDQ6PCQPnMPshMgZMAfjdxmYFMvVuVe"} ,"jsonrpc": "2.0", "id": "test","method":"getBalance"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getblockhashes">getBlockHashes</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"firstBlockIndex": 100, "blockCount": 20} ,"jsonrpc": "2.0", "id": "test","method":"getBlockHashes"}' http://localhost:8070/json_rpc
</pre>

<h2 id="gettransactionhashes">getTransactionHashes</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"firstBlockIndex": 100, "blockCount": 20} ,"jsonrpc": "2.0", "id": "test","method":"getBlockHashes"}' http://localhost:8070/json_rpc
</pre>

<h2 id="gettransactions">getTransactions</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"firstBlockIndex": 100, "blockCount": 20} ,"jsonrpc": "2.0", "id": "test","method":"getTransactions"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getunconfirmedtransactionhashes">getUnconfirmedTransactionHashes</h2>

<h3 id="no-parameters-1">no parameters</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {} ,"jsonrpc": "2.0", "id": "test","method":"getUnconfirmedTransactionHashes"}' http://localhost:8070/json_rpc
</pre>

<h3 id="addresses">addresses</h3>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"addresses": []} ,"jsonrpc": "2.0", "id": "test","method":"getUnconfirmedTransactionHashes"}' http://localhost:8070/json_rpc
</pre>

<h2 id="gettransaction">getTransaction</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"transactionHash": "c47ba0bad3c62318732dde8029542df3c06a1577ba9152f8212e754190b1e593"} ,"jsonrpc": "2.0", "id": "test","method":"getTransaction"}' http://localhost:8070/json_rpc
</pre>

<h2 id="sendtransaction">sendTransaction</h2>

<p>not working</p>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"anonymity":0, "fee":1000000,"transfers":[{"amount":100000000,"address":"D8ExoFUt2nU961ytoh3YGHb1wF5UoszHmEDjzoPvipdPHz5geH6SPZoddLoNAN5iSDQ6PCQPnMPshMgZMAfjdxmYFMvVuVe"}], "changeAddress": "D8ExoFUt2nU961ytoh3YGHb1wF5UoszHmEDjzoPvipdPHz5geH6SPZoddLoNAN5iSDQ6PCQPnMPshMgZMAfjdxmYFMvVuVe"},"jsonrpc": "2.0", "id": "test","method":"sendTransaction"}' http://localhost:8070/json_rpc
</pre>

<h2 id="getunspendouts">getUnspendOuts</h2>

<pre class="terminal">
curl -X POST -i -H "Accept: application/json" -d '{"params": {"address": "D8ExoFUt2nU961ytoh3YGHb1wF5UoszHmEDjzoPvipdPHz5geH6SPZoddLoNAN5iSDQ6PCQPnMPshMgZMAfjdxmYFMvVuVe"} ,"jsonrpc": "2.0", "id": "test","method":"getUnspendOuts"}' http://localhost:8070/json_rpc
</pre>
