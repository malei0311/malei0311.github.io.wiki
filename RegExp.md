# RegExp

## 获取 html 最后一组属性

```
var str = `<div a bb=cc d="ee" f='gg' x="<abc/>" "aa"=make test="ad'd" xx kk='ad"ds'>test string</div>`;
var re = /<[^>]*?(\s+[^>]*?(=('[^']*?'|"[^"]*?"|[^>]+?))?)*>/

str.match(re);

// ["<div a bb=cc d="ee" f='gg' x="<abc/>" "aa"=make test="ad'd" xx kk='ad"ds'>", " kk='ad"ds'", "='ad"ds'", "'ad"ds'"]
```

