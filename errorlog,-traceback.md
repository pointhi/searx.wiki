List of errors thrown by my searx instance (for debugging purpose)

### SSLError: \[Errno bad handshake\] (-1, 'Unexpected EOF')

```
ERROR:searx.search:engine crash: google
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 573, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/adapters.py", line 431, in send
    raise SSLError(e, request=request)
SSLError: [Errno bad handshake] (-1, 'Unexpected EOF')
```
```
ERROR:searx.search:engine crash: qwant
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 573, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/adapters.py", line 431, in send
    raise SSLError(e, request=request)
SSLError: [Errno bad handshake] (-1, 'Unexpected EOF')
```

```
ERROR:searx.search:engine crash: duckduckgo
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 573, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/adapters.py", line 431, in send
    raise SSLError(e, request=request)
SSLError: [Errno bad handshake] (-1, 'Unexpected EOF')
```

### SysCallError: (104, 'ECONNRESET')

```
ERROR:searx.search:engine crash: bing
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 573, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/adapters.py", line 370, in send
    timeout=timeout
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/packages/urllib3/connectionpool.py", line 533, in urlopen
    conn = self._get_conn(timeout=pool_timeout)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/packages/urllib3/connectionpool.py", line 239, in _get_conn
    conn.close()
  File "/usr/lib/python2.7/httplib.py", line 769, in close
    self.sock.close()   # close it manually... there may be other refs
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/packages/urllib3/contrib/pyopenssl.py", line 213, in close
    return self.connection.shutdown()
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/OpenSSL/SSL.py", line 1522, in shutdown
    self._raise_ssl_error(self._ssl, result)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/OpenSSL/SSL.py", line 1178, in _raise_ssl_error
    raise SysCallError(errno, errorcode.get(errno))
SysCallError: (104, 'ECONNRESET')
```

### XMLSyntaxError: Space required after the Public Identifier

```
RROR:searx.search:engine crash: gigablast
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 579, in send
    r = dispatch_hook('response', hooks, r, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/hooks.py", line 41, in dispatch_hook
    _hook_data = hook(hook_data, **kwargs)
  File "/usr/local/searx/searx/search.py", line 110, in process_callback
    search_results = callback(response)
  File "/usr/local/searx/searx/engines/gigablast.py", line 55, in response
    dom = etree.fromstring(resp.content)
  File "lxml.etree.pyx", line 3103, in lxml.etree.fromstring (src/lxml/lxml.etree.c:70569)
  File "parser.pxi", line 1828, in lxml.etree._parseMemoryDocument (src/lxml/lxml.etree.c:106403)
  File "parser.pxi", line 1716, in lxml.etree._parseDoc (src/lxml/lxml.etree.c:105194)
  File "parser.pxi", line 1086, in lxml.etree._BaseParser._parseDoc (src/lxml/lxml.etree.c:99876)
  File "parser.pxi", line 580, in lxml.etree._ParserContext._handleParseResultDoc (src/lxml/lxml.etree.c:94350)
  File "parser.pxi", line 690, in lxml.etree._handleParseResult (src/lxml/lxml.etree.c:95786)
  File "parser.pxi", line 620, in lxml.etree._raiseParseError (src/lxml/lxml.etree.c:94853)
XMLSyntaxError: Space required after the Public Identifier, line 1, column 60
```

### IndexError: list index out of range

```
ERROR:searx.search:engine crash: google
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 579, in send
    r = dispatch_hook('response', hooks, r, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/hooks.py", line 41, in dispatch_hook
    _hook_data = hook(hook_data, **kwargs)
  File "/usr/local/searx/searx/search.py", line 110, in process_callback
    search_results = callback(response)
  File "/usr/local/searx/searx/engines/google.py", line 228, in response
    title = extract_text(result.xpath(title_xpath)[0])
IndexError: list index out of range
```

### ConnectionError: ('Connection aborted.', BadStatusLine("''",))

```
ERROR:searx.search:engine crash: google
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 573, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/adapters.py", line 415, in send
    raise ConnectionError(err, request=request)
ConnectionError: ('Connection aborted.', BadStatusLine("''",))
```

```
ERROR:searx.search:engine crash: wikidata
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 573, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/adapters.py", line 415, in send
    raise ConnectionError(err, request=request)
ConnectionError: ('Connection aborted.', BadStatusLine("''",))
```

```
ERROR:searx.search:engine crash: wikipedia
Traceback (most recent call last):
  File "/usr/local/searx/searx/search.py", line 38, in search_request_wrapper
    return fn(url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 80, in get
    return request('get', url, **kwargs)
  File "/usr/local/searx/searx/poolrequests.py", line 73, in request
    response = session.request(method=method, url=url, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 465, in request
    resp = self.send(prep, **send_kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/sessions.py", line 573, in send
    r = adapter.send(request, **kwargs)
  File "/usr/local/searx/searx-ve/local/lib/python2.7/site-packages/requests/adapters.py", line 415, in send
    raise ConnectionError(err, request=request)
ConnectionError: ('Connection aborted.', BadStatusLine("''",))
```