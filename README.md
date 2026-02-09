# LuaSec

`LuaSec` is a binding for OpenSSL library to provide TLS/SSL communication. It takes an already established TCP connection and creates a secure session between the peers. See the following example of a client and server communication using `LuaSec`:

```Lua
-- Client Code
require("socket")
require("ssl")

-- TLS/SSL client parameters (omitted)
local params
 
local conn = socket.tcp()
conn:connect("127.0.0.1", 8888)
 
-- TLS/SSL initialization
conn = ssl.wrap(conn, params)
conn:dohandshake()
--
print(conn:receive("*l"))
conn:close()
```

```lua
-- Server Code
require("socket")
require("ssl")

-- TLS/SSL server parameters (omitted)
local params 
 
local server = socket.tcp()
server:bind("127.0.0.1", 8888)
server:listen()
local conn = server:accept()

-- TLS/SSL initialization
conn = ssl.wrap(conn, params)
conn:dohandshake()
--
conn:send("one line\n")
conn:close()
```

`LuaSec` needs a set of information (such as protocol, key, certificate, etc.) to wrap the TCP connection. For instance, we can use the following parameters in the example above:

```lua
-- Client parameters
local params = {
  mode = "client",
  protocol = "any",
  key = "/etc/certs/clientkey.pem",
  certificate = "/etc/certs/client.pem",
  cafile = "/etc/certs/CA.pem",
  verify = "peer",
  options = {"all", "no_sslv3"}
}
```

```lua
-- Server parameters
local params = {
  mode = "server",
  protocol = "tlsv1_2",
  key = "/etc/certs/serverkey.pem",
  certificate = "/etc/certs/server.pem",
  cafile = "/etc/certs/CA.pem",
  verify = {"peer", "fail_if_no_peer_cert"},
  options = "all"
}
```

### License

See `https://github.com/OneLuaPro/lua-openssl/blob/master/LICENSE`.

***

### Index
* [ssl.config](#ssl_config)
* [ssl.loadcertificate](#ssl_loadcertificate)
* [ssl.newcontext](#ssl_newcontext)
* [ssl.wrap](#ssl_wrap)
* [conn:close](#conn_close)
* [conn:dohandshake](#conn_dohandshake)
* [conn:exportkeyingmaterial](#conn_exportkeyingmaterial)
* [conn:getalpn](#conn_getalpn)
* [conn:getfinished](#conn_getfinished)
* [conn:getlocalcertificate](#conn_getlocalcertificate)
* [conn:getlocalchain](#conn_getlocalchain)
* [conn:getpeercertificate](#conn_getpeercertificate)
* [conn:getpeerchain](#conn_getpeerchain)
* [conn:getpeerverification](#conn_getpeerverification)
* [conn:getpeerfinished](#conn_getpeerfinished)
* [conn:getsniname](#conn_getsniname)
* [conn:getstats](#conn_getstats)
* [conn:info](#conn_info)
* [conn:receive](#conn_receive)
* [conn:send](#conn_send)
* [conn:setdane](#conn_setdane)
* [conn:setstats](#conn_setstats)
* [conn:settimeout](#conn_settimeout)
* [conn:settlsa](#conn_settlsa)
* [conn:sni](#conn_sni)
* [conn:want](#conn_want)
* [cert:digest](#cert_digest)
* [cert:extensions](#cert_extensions)
* [cert:getsignaturename](#cert_getsignaturename)
* [cert:issued](#cert_issued)
* [cert:issuer](#cert_issuer)
* [cert:notbefore](#cert_notbefore)
* [cert:notafter](#cert_notafter)
* [cert:pem](#cert_pem)
* [cert:pubkey](#cert_pubkey)
* [cert:serial](#cert_serial)
* [cert:setencode](#cert_setencode)
* [cert:subject](#cert_subject)
* [cert:validat](#cert_validat)
* [https.request](#https_request)

***
### <a id="ssl_config"></a>ssl.config

Is a table with another tables that export information about OpenSSL's options, algorithms, curves, protocols, and capabilities.

***
### <a id="ssl_loadcertificate"></a>ssl.loadcertificate(str)

Loads a X509 certificate from a string representation. See [cert:pem()](#user-content-cert_pem)

***
### <a id="ssl_newcontext"></a>ssl.newcontext(params)

Creates a context that is used to wrap a TCP connection. In case of errors, the function returns <tt>nil</tt>, followed by an error message.

<tt>params</tt> is a table that contains parameters to create the context. These parameters can be:


<table>

<tr>
<td>Key</td>
<td>Value Type</td>
<td>Value</td>
<td>Mandatory</td>
</tr>

<tr>
<td>mode</td>
<td>String</td>
<td><ul>
<li>"client"</li>
<li>"server"</li>
</ul>
</td>
<td>Yes</td>
</tr>

<tr>
<td>protocol</td>
<td>String</td>
<td>
<ul>
<li>"any": the SSL library selects the protocol (use `options` to disable the protocols you do not want to use)</li>
<li>"tlsv1": for TLS version 1</li>
<li>"tlsv1_1": for TLS version 1.1</li>
<li>"tlsv1_2": for TLS version 1.2</li>
<li>"tlsv1_3": for TLS version 1.3 (if available)</li>
</ul>
</td>
<td>Yes</td>
</tr>

<tr>
<td>alpn</td>
<td>
<ul>
<li>for client: String / Array of strings</li>
<li>for server: Function / Array of strings</li>
</ul>
</td>
<td>For client, set the protocol or an array of protocols (in descending order of preference). The server can also set an array of protocols (in descending order of preference) or a callback that must return a protocol name or an array.
</td>
<td>No</td>
</tr>

<tr>
<td>cafile</td>
<td>String</td>
<td>Path to the file that contains a set of trusting certificates (in PEM format).</td>
<td>No</td>
</tr>

<tr>
<td>capath</td>
<td>String</td>
<td>Path to the directory that constains a set of files with trusting certificates.</td>
<td>No</td>
</tr>

<tr>
<td>certificate</td>
<td>String</td>
<td>Path to the file that contains the chain certificates. These must be in PEM format and must be sorted starting from the subject's certificate (client or server), followed by intermediate CA certificates if applicable, and ending at the highest level CA.</td>
<td>No</td>
</tr>

<tr>
<td>certificates</td>
<td>Array</td>
<td>It allows to inform more than one certificate. Each element of array is a table with fields <code>certificate</code> (path to the certificate file), <code>key</code> (path to the key file), and <code>password</code> (string or function). If you set <code>certificates</code> field, LuaSec will ignore the fields <code>certificate</code>, <code>key</code>, and <code>password</code> from "main" configuration table.</td>
<td>No</td>
</tr>

<tr>
<td>ciphers</td>
<td>String</td>
<td>The ciphersuites to be used in TLS 1.3 the connection (if available).</td>
<td>No</td>
</tr>

<tr>
<td>ciphersuites</td>
<td>String</td>
<td>The list of ciphers to be used in the connection.</td>
<td>No</td>
</tr>

<tr>
<td>curve</td>
<td>String</td>
<td>Select the elliptic curve.</td>
<td>No</td>
</tr>

<tr>
<td>curves_list</td>
<td>String</td>
<td>A list of curves separated by colon. When both <tt>curve</tt> and <tt>curves_list</tt> were set, if OpenSSL supports elliptic curve and curves list, the last is used. If OpenSSL supports elliptic curve and does not support curves list, the former is used.</td>
<td>No</td>
</tr>

<tr>
<td>dane</td>
<td>
Boolean
</td>
<td>
A <code>true</code> value enables DNS-based Authentication of Named Entities (DANE). A table with <code>"no_ee_namechecks"</code> also enables DANE and set the respective flag.
</td>
<td>No</td>
</tr>

<tr>
<td>depth</td>
<td>Number</td>
<td>Maximum depth in the certificate chain verification.</td>
<td>No</td>
</tr>

<tr>
<td>dhparam</td>
<td>Function</td>
<td>This callback function must return the DH parameters, used in the handshake.</td>
<td>No</td>
</tr>

<tr>
<td>key</td>
<td>String</td>
<td>Path to the file that contains the key (in PEM format).</td>
<td>No</td>
</tr>

<tr>
<td>options</td>
<td>String / Table</td>
<td>Options to change the behaviour of the OpenSSL library. Use an array of strings for multiple options.  See <tt>ssl.config.options</tt> for available options.</td>
<td>No</td>
</tr>

<tr>
<td>password</td>
<td>String / Function</td>
<td>Password of the encrypted key, or a callback function that returns it. If the callback does not return a string, a null password is used.</td>
<td>No</td>
</tr>

<tr>
<td>psk</td>
<td>
<ul>
<li>for client: Function</li>
<li>for server: Function / Table</li>
</ul>
<td>Set a callback for pre-shared key. For client, it is a callback that receives as parameters: the identity hint (<code>string<code> or <code>nil<code>), maximum identity length (<code>number<code>) allowed to return, and maximum PSK length (<code>number</code>) to return. The callback must return the identity (<code>string</code>) and the PSK (<code>string</code>). For the server, it can be a function callback that receives the identity (<code>string</code>) and the maximum PSK length (<code>number</code>). The callback returns the PSK (<code>string</code>). The server can also setup a table with two fields: <code>hint</code> and <code>callback</code>. The identity hint (<code>string</code>) is sent to the client during the handshake; the callback is the same explained before.
</td>
<td>No</td>
</tr>

<tr>
<td>verify</td>
<td>String / Table</td>
<td>Options used to verify the certificates. Use an array of strings for multiple options.
<ul>
<li>"none"</li>
<li>"peer"</li>
<li>"client_once"</li>
<li>"fail_if_no_peer_cert"</li>
</ul>
</td>
<td>No</td>
</tr>

<tr>
<td>verifyext</td>
<td>String / Table</td>
<td>Extra options for handshake.
<ul>
<li>"lsec_continue": Handshake will not stop if an error occurs.</li>
<li>"lsec_ignore_purpose": Do not check the "purpose" flag (server/client) of the certificate.</li>
<li>"crl_check": Verify the leaf certificate against the CRL list.</li>
<li>"crl_check_chain": Verify all the certificate chain against the CRL list.</li>
</ul>
</td>
<td>No</td>
</tr>

</table>

Please, see [OpenSSL documentation](http://www.openssl.org/docs/) for more information.

***
### <a id="ssl_wrap"></a>ssl.wrap(sock, params)

Wraps the TCP connection <tt>sock</tt> and returns a new object that is used to establish a secure session. In case of error, the function returns <tt>nil</tt>, followed by an error message.

<tt>ssl.wrap</tt> needs a context, which provides parameters such as protocol, certificate, key, etc., in order to create the new connection object. You can provide a already created context in <tt>params</tt> or a table with the parameters. In this case, <tt>ssl.wrap</tt> calls <tt>ssl.newcontext</tt> to obtain the context.

Note: <tt>ssl.wrap</tt> invalidates the socket passed as argument. This prevents the garbage collector to close the TCP connection when the socket object is disposed.

***
### <a id="conn_close"></a>conn:close()
Closes the connection.

***
### <a id="conn_dohandshake"></a>conn:dohandshake()

Performs theTLS/SSL handshake to establesh the secure connection. In case of success, the function returns <tt>true</tt>, otherwise, <tt>false</tt> followed by an error message.

If timeout is set, <tt>conn:dohandshake</tt> can return <tt>false</tt> followed by <tt>"wantread"</tt> or <tt>"wantwrite"</tt> to indicate that the handshake was not finished yet. You have to wait the connection to be readable or writable, respectively (you can use <tt>socket.select</tt>), then call <tt>conn:dohandshake</tt> again to finish the operation.

For example:

    local succ, msg
    conn:settimeout(0)
    while not succ do
      succ, msg = conn:dohandshake()
      if msg == "wantread" then
        socket.select({conn}, nil)
      elseif msg == "wantwrite" then
        socket.select(nil, {conn})
      else
        -- other errors
      end
    end

***
### <a id="conn_exportkeyingmaterial"></a>conn:exportkeyingmaterial()

Returns some keying material used in the TLS connection creation.

***
### <a id="conn_getalpn"></a>conn:getalpn()

Returns the selected protocol.

***
### <a id="conn_getfinished"></a>conn:getfinished()

Returns the latest "Finished" message sent out.

***
### <a id="conn_getlocalcertificate"></a>conn:getlocalcertificate([n])

Returns the nth certificate of the chain sent to our peer.

Default value to `n` is 1.

***
### <a id="conn_getlocalchain"></a>conn:getlocalchain()

Returns the chain of certificates sent to the peer.

***
### <a id="conn_getpeercertificate"></a>conn:getpeercertificate([n])

Returns the nth certificate of the peer's chain certificate that we are connected with.

Default value to `n` is 1.

***
### <a id="conn_getpeerchain"></a>conn:getpeerchain()

Returns the chain certificate from the peer that we are connected with.

***
### <a id="conn_getpeerverification"></a>conn:getpeerverification()

Returns the verification state of the peer's chain certificate.

***
### <a id="conn_getpeerfinished"></a>conn:getpeerfinished()

Returns the latest "Finished" message received.

***
### <a id="conn_getsniname"></a>conn:getsniname()

Returns the severname value specified in the handshake.

***
### <a id="conn_getstats"></a>conn:getstats()

Returns accounting information on the connection, useful for throttling of bandwidth.
The method returns the number of bytes received, the number of bytes sent, and the age of the connection object in seconds.

***
### <a id="conn_info"></a>conn:info([field])

If <tt>field</tt> is omitted, this function returns a table with information about the connection.
* algbits
* authentication
* bits
* cipher
* compression
* encryption
* export
* key
* mac
* protocol

If <tt>field</tt> is present, this function returns its value only.

***
### conn:receive(\[[pattern][, prefix]])

Reads data from the connection conn, according to the specified read pattern:
* <tt>'*a'</tt>: reads from the connection until it is closed. No end-of-line translation is performed;
* <tt>'*l'</tt>: reads a line of text from the connection. The line is terminated by a LF character (ASCII 10), optionally preceded by a CR character (ASCII 13). The CR and LF characters are not included in the returned line. In fact, all CR characters are ignored by the pattern. This is the default pattern;
* number: causes the method to read a specified number of bytes from the socket.

The parameter prefix is an optional string to be concatenated to the beginning of any received data before return.

If successful, the method returns the received pattern. In case of error, the method returns <tt>nil</tt> followed by an error message.

Among the error messages, <tt>"closed"</tt> indicates that the connection was closed before the transmission was completed; <tt>"wantread"</tt> and <tt>"wantwrite"</tt> indicates that a timeout occurred during the operation. Also, after the error message, the function returns the partial result of the transmission.

In the case of <tt>"wantread"</tt> or <tt>"wantwrite"</tt> errors, you should wait the connection to be ready for reading or writing, respectively, and call <tt>conn:receive</tt> again.

***
### <a id="conn_send"></a>conn:send(data \[, i [, j]])

Sends data through the connection.

<tt>data</tt> is the string to be sent. The optional arguments <tt>i</tt> and <tt>j</tt> work exactly like the standard <tt>string.sub</tt> Lua function to allow the selection of a substring to be sent.

If successful, the method returns the index of the last byte within <tt>[i, j]</tt> that has been sent. Notice that, if <tt>i</tt> is 1 or absent, this is effectively the total number of bytes sent. In case of error, the method returns <tt>nil</tt>, followed by an error message and the index of the last byte within <tt>[i, j]</tt> that has been sent. You might want to try again from the byte following that. 

Among the error messages, <tt>"closed"</tt> indicates that the connection was closed before the transmission was completed; <tt>"wantread"</tt> and <tt>"wantwrite"</tt> indicates that a timeout occured during the operation.

In the case of <tt>"wantread"</tt> or <tt>"wantwrite"</tt> errors, you should wait the connection to be ready for reading or writing, respectively, and call <tt>conn:send</tt> again.

***
### <a id="conn_setdane"></a>conn:setdane(basedomain)

This function enables the use of DNS-based Authentication of Named Entities (DANE) in the connection. It must be called before the handshake. `basedomain` will be the primary reference for certificate name checks.

Note that `dane` field must be `true` when creating a new context in order to use DANE.

***
### <a id="conn_setstats"></a>conn:setstats(received, sent, age)

Resets accounting information on the connection, useful for throttling of bandwidth.

Received is a number with the new number of bytes received. Sent is a number with the new number of bytes sent. Age is the new age in seconds.

The method returns 1 in case of success and nil otherwise.

***
### <a id="conn_settimeout"></a>conn:settimeout(value \[, mode])

Changes the timeout values for the connection. By default, the operations <tt>conn:send</tt>, <tt>conn:receive</tt>, and <tt>conn:dohandshake</tt> will block indefinitely, until the operation completes. When a timeout is set and the specified amount of time has elapsed, the affected methods give up and fail with an error code.

The amount of time to wait is specified as the <tt>value</tt> parameter, in seconds. There are two timeout modes and both can be used together for fine tuning:
* <tt>'b'</tt>: block timeout. Specifies the upper limit on the amount of time LuaSec can be blocked by the operating system while waiting for completion of any single I/O operation. This is the default mode;
* <tt>'t'</tt>: total timeout. Specifies the upper limit on the amount of time LuaSec can block a Lua script before returning from a call.

The <tt>nil</tt> timeout value allows operations to block indefinitely. Negative timeout values have the same effect.

***
### <a id="conn_settlsa"></a>conn:settlsa(usage, selector, mtype, data)

This function can be called one or more times to load the TLSA records. It must be called before the handshake.

***
<a id="conn_sni" href="#"></a>
### conn:sni(name)  
### conn:sni(map \[, strict\])

Client uses the first form to inform the <tt>name</tt> (string) to connect to a server. This function must be called after <tt>ssl.wrap()</tt> and before <tt>conn:dohandshake()</tt>.

The server uses the second form to register pairs of \<name,context\>, using parameter <tt>map</tt> (table). OpenSSL will match the name informed by the client to recover the context to use in the handshake. 

When the name informed by the client was not registered by the server, if <tt>strict</tt> is <tt>true</tt>, the handshake fails. If <tt>strict</tt> is <tt>false</tt>,  the server uses the context passed in <tt>ssl.wrap()</tt> call and the handshake proceeds.

***
### <a id="conn_want"></a>conn:want()

Informs the reason that triggers the timeout in the last call of <tt>conn:send</tt>, <tt>conn:receive</tt>, or <tt>conn:dohandshake</tt>. The string <tt>"read"</tt> indicates the operation was not performed because the connection was not ready for reading. In the same way, <tt>"write"</tt> indicates the connection was not ready for writing. If the operations were successfully complited, the string <tt>"nothing"</tt> is returned.

***
### <a id="cert_digest"></a>cert:digest([alg])

Computes the certificate fingerprint.

`alg` can be `"sha1"` (default), `"sha256"`, or `"sha512"`.

***
### <a id="cert_extensions"></a>cert:extensions()

Retrieves the extension fields from certificate.

***
### <a id="cert_getsignaturename"></a>cert:getsignaturename()

Retrieves the signature's name of the certificate.

***
### <a id="cert_issued"></a>cert:issued(subject)

Verifies if certificate `cert` issued the certificate `subject`.

***
### <a id="cert_issuer"></a>cert:issuer()

Retrives the Issuer field from certificate.

***
### <a id="cert_notbefore"></a>cert:notbefore()

Returns the "not before" date.

***
### <a id="cert_notafter"></a>cert:notafter()

Returns the "not after" date.

***
### <a id="cert_pem"></a>cert:pem()

Exports the certificate as string in PEM format. See [ssl.loadcertificate()](#user-content-ssl_loadcertificate)

***
### <a id="cert_pubkey"></a>cert:pubkey()

Returns the public key in PEM format.

***
### <a id="cert_serial"></a>cert:serial()

Returns the certificate's Serial Number.
***
### <a id="cert_setencode"></a>cert:setencode(encode)

Set how strings like hostname or email are encoded in the certificate.

Supported encodes: `"ai5"` for ASCII and `"utf8"` for UTF-8.

***
### <a id="cert_subject"></a>cert:subject()

Retrives the Subject from certificate.

***
### <a id="cert_validat"></a>cert:validat(t)

Checks if the certificate is valid in a given time.

***
### <a id="https_request"></a>https.request(url [ , body])

This is a simple HTTPS client built on top of LuaSocket's HTTP module. This function creates a custom <tt>create</tt> function, that performs the secure connection with the server, and passes it to LuaSocket.

If <tt>url</tt> is a table, it should contain an union of LuaSocket's HTTP options and LuaSec configuration. However, the current implementation does not support proxy nor URL redirection, so the fields <tt>redirect</tt> and <tt>proxy</tt> are not supported in <tt>url</tt>. Also, setting <tt>http.PROXY</tt> is not permitted.

In the case <tt>url</tt> is a string, the module uses the following default configuration to establish the connection:

    default = {
      protocol = "any",
      options = "all",
      verify = "none",
    }

The parameter <tt>body</tt> is an optional string sent as request body.

In case of failure, <tt>https.requet</tt> returns <tt>nil</tt> followed by an error message. In case of success, if <tt>url</tt> is a string, the function returns the response's body, status code, headers, and status line. If <tt>url</tt> is a table, the function returns the same results, except the response's body is replaced by the value 1.

For example:

    local res, code, headers, status = https.request("https://www.site.com.br")
    
    local one, code, headers, status = https.request {
      url = "https://www.site.com.br",
      sink = ltn12.sink.file(io.stdout),
      protocol = "any",
      options = "all",
      verify = "none",
    }