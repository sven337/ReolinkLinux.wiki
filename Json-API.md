There's a PDF with the documentation but it is not great.
Let's look at the real code - cgiserver.cgi.

Some [vulnerabilities](https://talosintelligence.com/vulnerability_reports/TALOS-2021-1421) have been found before.

Looks like the tool is built with libjson:
```
  __assert_fail("type_ == nullValue || type_ == objectValue","/home/lgb/ipc_v18/opensource/libjson/src/json_value.cpp",1065,
                "const Json::Value& Json::Value::operator[](const char*) const");
```

Let us find what version of libjson, get it built and loaded up in Ghidra for best identification.
Seems like they used buildroot.org to build a GCC 6 version, sadly that doesn't build on my modern system.

Function `cgi_find_j2s` handles the Search API?
Stream types are "main", "sub" and "autotrack" -- I did not know that one, after testing it appears to be "sub" on channel1 only (so redundant with searching channel1).
