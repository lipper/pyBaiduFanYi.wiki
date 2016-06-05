<p>Welcome to the pyBaiduFanYi wiki!</p>



[Target]


<p>Web access Baidu Fanyi through api, write by Python 2.7.9 |Anaconda 2.2.0 (64-bit)</p>




[Content or plan]

<p>1. Full utf-8 codec</p>
<p>

2. BaiduFanyi api accessing</p>
<p>

3. log4py</p>
<p>

4. python accesses local file database: sqlite</p>




[Q & A]

<p>1. Get baidufanyi api helper document</p>
<p>

http://api.fanyi.baidu.com/api/trans/product/index</p>




<div class="main cf">
<div class="left-wrap" id="leftWrap">
<div class="left-title">API接入文档</div>
<div class="nav-list">
<a href="#joinFile" class="current nav-item">HTTP接入文档</a>
<a href="#errorCode" class="nav-item">错误码列表</a>
<a href="#languageList" class="nav-item">语言列表</a>
<a href="#allDemos" class="nav-item">各语言DEMO</a>
<a href="#appendix" class="nav-item">常见问题</a>
</div>
</div>
<div class="main-wrap">
<div class="page-title">
<h2>API接入文档</h2>
<div class="right-link">
<a href="http://durobot-image-resource.bj.bcebos.com/bdtranslate/doc%26sdk.zip"><i class="ico-download"></i>下载API接入文档</a>
</div>
</div>
<div class="page-main">
<div class="list-title" id="joinFile">
HTTP接入文档<span class="list-title-dot"></span>
</div>
<div class="second-wrap">
<p >百度翻译API通过HTTP接口对外提供多语种互译服务。您只需要通过调用百度翻译API，传入待翻译的内容，并指定要翻译的源语言（支持源语言语种自动检测）和目标语言种类，就可以得到相应的翻译结果。</p>
<br/>
<p>翻译API HTTP地址：</p>
<p class="color-blue txt-indent">http://api.fanyi.baidu.com/api/trans/vip/translate</p>
<br/>
<p class="above-table">您需要向该地址通过POST或GET方法发送下列字段来访问服务</p>
<table class="info-table">
<tr>
<th>字段名</th>
<th>类型</th>
<th>必填参数</th>
<th>描述</th>
<th class="last-co">备注</th>
</tr>
<tr>
<td>q</td>
<td>TEXT</td>
<td>Y</td>
<td>请求翻译query</td>
<td>UTF-8编码</td>
</tr>
<tr>
<td>from</td>
<td>TEXT</td>
<td>Y</td>
<td>翻译源语言</td>
<td><a href="#languageList" class="nav-item">语言列表</a>(可设置为auto)</td>
</tr>
<tr>
<td>to</td>
<td>TEXT</td>
<td>Y</td>
<td>译文语言</td>
<td><a href="#languageList" class="nav-item">语言列表</a>(不可设置为auto)</td>
</tr>
<tr>
<td>appid</td>
<td>INT</td>
<td>Y</td>
<td>APP ID</td>
<td>可在<a class="console-tab" href="/api/trans/product/desktop?req=developer">管理控制台</a>查看</td>
</tr>
<tr>
<td>salt</td>
<td>INT</td>
<td>Y</td>
<td>随机数</td>
<td></td>
</tr>
<tr>
<td>sign</td>
<td>TEXT</td>
<td>Y</td>
<td>签名</td>
<td>appid+q+salt+密钥 的MD5值</td>
</tr>
</table>
<p class="below-table">签名是为了保证调用安全，使用MD5算法生成的一段字符串，生成的签名长度为 32位，签名中的英文字符均为小写格式</p>
<br/>
<p>为保证翻译质量，请将单次请求长度控制在 6000 bytes以内。（汉字约为2000个）</p>
<br/>
<p>签名生成方法如下：</p>
<p class="txt-indent">1、将请求参数中的 APPID(appid), 翻译query(q, 注意为UTF-8编码), 随机数(salt), 以及平台分配的密钥(可在<a class="console-tab" href="/api/trans/product/desktop?req=developer">管理控制台</a>查看)</p>
<div class="p-indent"><p class="txt-indent">按照 appid+q+salt+密钥  的顺序拼接得到字符串1。</p></div>
<p class="txt-indent">2、对字符串1做md5，得到32位小写的sign。</p>
<br/>
<p>注意:</p>
<p class="txt-indent">1、请先将需要翻译的文本转换为UTF-8编码</p>
<p class="txt-indent">2、在发送HTTP请求之前需要对各字段做<a href="#appendix" class="nav-item">URL encode</a>。</p>
<p class="txt-indent">3、在生成签名拼接 appid+q+salt+密钥 字符串时，q不需要做URL encode，在生成签名之后，发送HTTP请求之前才需要对要发送的待翻译文本字段q做URL encode。</p>
<p class="tip-second">返回结果是json格式，包含以下字段：</p>
<table class="info-table">
<tr>
<th>字段名</th>
<th>类型</th>
<th>描述</th>
</tr>
<tr>
<td>from</td>
<td>TEXT</td>
<td>翻译源语言</td>
</tr>
<tr>
<td>to</td>
<td>TEXT</td>
<td>译文语言</td>
</tr>
<tr>
<td>trans_result</td>
<td>MIXED LIST</td>
<td>翻译结果</td>
</tr>
<tr>
<td>src</td>
<td>TEXT</td>
<td>原文</td>
</tr>
<tr>
<td>dst</td>
<td>TEXT</td>
<td>译文</td>
</tr>
</table>
<p class="below-table">其中 trans_result 包含了 src 和 dst 字段。</p>
<br/>
<p>例：将apple从英文翻译成中文：</p>
<div>请求参数：</div>
<div >
<p class="txt-indent">q=apple</p>
<p class="txt-indent">from=en</p>
<p class="txt-indent">to=zh</p>
<p class="txt-indent">appid=2015063000000001</p>
<p class="txt-indent">salt=1435660288</p>
<p class="txt-indent">平台分配的密钥: 12345678</p>
</div>
<p>生成sign：</p>
<p><span class="txt-gt">&gt;</span>拼接字符串1</p>
<p class="txt-indent">拼接<span class="text-green">appid=2015063000000001</span>+<span class="text-cyan">q=apple</span>+<span class="text-yellow">salt=1435660288</span>+<span class="text-gray">密钥=12345678</span></p>
<p class="txt-indent">得到字符串1 =<span class="text-green">2015063000000001</span><span class="text-cyan">apple</span><span class="text-yellow">1435660288</span><span class="text-gray">12345678</span></p>
<p><span class="txt-gt">&gt;</span>计算签名sign（对字符串1做md5加密，注意计算md5之前，串1必须为UTF-8编码）</p>
<p class="txt-indent">sign=md5(2015063000000001apple143566028812345678)</p>
<p class="txt-indent">sign=f89f9594663708c1605f3d736d01d2d4</p>
<p>完整请求为：</p>
<p class="p-indent"><a target="_blank" href="http://api.fanyi.baidu.com/api/trans/vip/translate?q=apple&from=en&to=zh&appid=2015063000000001&salt=1435660288&sign=f89f9594663708c1605f3d736d01d2d4">http://api.fanyi.baidu.com/api/trans/vip/translate?q=apple&from=en&to=zh&appid=2015063000000001&salt=1435660288&sign=f89f9594663708c1605f3d736d01d2d4</a></p>
<p>也可以使用POST方法传送需要的参数。</p>
</div>
<div class="list-title" id="errorCode">
错误码列表<span class="list-title-dot"></span>
</div>
<div class="second-wrap">
<p>当翻译结果无法正常返回时，请参考下表处理：</p>
</div>
<div class="second-wrap twocolumn">
<table class="info-table">
<tr>
<th>错误码</th>
<th>含义</th>
<th>解决方法</th>
</tr>
<tr>
<td>52000</td>
<td>成功</td>
<td></td>
</tr>
<tr>
<td>52001</td>
<td>请求超时</td>
<td>重试</td>
</tr>
<tr>
<td>52002</td>
<td>系统错误</td>
<td>重试</td>
</tr>
<tr>
<td>52003</td>
<td>未授权用户</td>
<td>检查您的<a class="console-tab" href="/api/trans/product/desktop?req=developer">appid</a>是否正确</td>
</tr>
<tr>
<td>54000</td>
<td>必填参数为空</td>
<td>检查是否少传<a href="#joinFile" class="nav-item">参数</a></td>
</tr>
<tr>
<td>58000</td>
<td>客户端IP非法</td>
<td class="twoline-td">检查您填写的<a class="console-tab" href="/api/trans/product/desktop?req=developer">IP地址</a>是否正确<br>可修改您填写的服务器IP地址</td>
</tr>
<tr>
<td>54001</td>
<td>签名错误</td>
<td>请检查您的签名生成方法</td>
</tr>
<tr>
<td>54003</td>
<td>访问频率受限</td>
<td>请降低您的调用频率</td>
</tr>
<tr>
<td>58001</td>
<td>译文语言方向不支持</td>
<td>检查译文语言是否在语言列表里</td>
</tr>
<tr>
<td>54004</td>
<td>账户余额不足</td>
<td>前往<a class="console-tab" href="/api/trans/product/desktop">管理控制台</a>为账户充值</td>
</tr>
<tr>
<td>54005</td>
<td>长query请求频繁</td>
<td>请降低长query的发送频率，3s后再试</td>
</tr>
</table>
</div>
<div class="list-title" id="languageList">
语言列表<span class="list-title-dot"></span>
</div>
<div class="second-wrap">
<p>源语言语种不确定时可设置为 auto，目标语言语种不可设置为 auto。</p>
</div>
<div class="second-wrap twocolumn">
<table class="info-table">
<tr>
<th>语言简写</th>
<th>名称</th>
</tr>
<tr>
<td>auto</td>
<td>自动检测</td>
</tr>
<tr>
<td>zh</td>
<td>中文</td>
</tr>
<tr>
<td>en</td>
<td>英语</td>
</tr>
<tr>
<td>yue</td>
<td>粤语</td>
</tr>
<tr>
<td>wyw</td>
<td>文言文</td>
</tr>
<tr>
<td>jp</td>
<td>日语</td>
</tr>
<tr>
<td>kor</td>
<td>韩语</td>
</tr>
<tr>
<td>fra</td>
<td>法语</td>
</tr>
<tr>
<td>spa</td>
<td>西班牙语</td>
</tr>
<tr>
<td>th</td>
<td>泰语</td>
</tr>
<tr>
<td>ara</td>
<td>阿拉伯语</td>
</tr>
<tr>
<td>ru</td>
<td>俄语</td>
</tr>
<tr>
<td>pt</td>
<td>葡萄牙语</td>
</tr>
<tr>
<td>de</td>
<td>德语</td>
</tr>
<tr>
<td>it</td>
<td>意大利语</td>
</tr>
<tr>
<td>el</td>
<td>希腊语</td>
</tr>
<tr>
<td>nl</td>
<td>荷兰语</td>
</tr>
<tr>
<td>pl</td>
<td>波兰语</td>
</tr>
<tr>
<td>bul</td>
<td>保加利亚语</td>
</tr>
<tr>
<td>est</td>
<td>爱沙尼亚语</td>
</tr>
<tr>
<td>dan</td>
<td>丹麦语</td>
</tr>
<tr>
<td>fin</td>
<td>芬兰语</td>
</tr>
<tr>
<td>cs</td>
<td>捷克语</td>
</tr>
<tr>
<td>rom</td>
<td>罗马尼亚语</td>
</tr>
<tr>
<td>slo</td>
<td>斯洛文尼亚语</td>
</tr>
<tr>
<td>swe</td>
<td>瑞典语</td>
</tr>
<tr>
<td>hu</td>
<td>匈牙利语</td>
</tr>
<tr>
<td>cht</td>
<td>繁体中文</td>
</tr>
</table>
</div>
<div class="list-title" id="allDemos">
各语言DEMO<span class="list-title-dot"></span>
</div>
<div class="second-wrap">
<p>PHP 版（<a href="http://durobot-image-resource.bj.bcebos.com/bdtranslate/php-demo/php.zip">点击下载</a>）</p>
<p>JS 版（<a href="http://durobot-image-resource.bj.bcebos.com/bdtranslate/js-demo/js-sdk.zip">点击下载</a>）</p>
<p>Python 版（<a href="http://durobot-image-resource.bj.bcebos.com/bdtranslate/python-demo/python.zip">点击下载</a>）</p>
<p>C 版（<a href="http://durobot-image-resource.bj.bcebos.com/bdtranslate/c-demo/C.zip">点击下载</a>）</p>
<p>Java 版（<a href="http://durobot-image-resource.bj.bcebos.com/bdtranslate/java-demo/java.zip">点击下载</a>）</p>
<br/>
<br/></div>
<div class="list-title" id="appendix">
常见问题<span class="list-title-dot"></span>
</div>
<div class="second-wrap">
<p>1. 如何在一次请求中翻译多个单词或者多段文本?</p>
<p class="p-indent">您可以在发送的字段q中用换行符（在多数编程语言中为转义符号 \n ）来分隔要翻译的多个单词或者多段文本，这样您就能得到多个单词或多段文本独立的翻译结果了。注意在发送请求之前对q字段做URL encode！</p>
<br/>
<p>2. 什么是URL encode？</p>
<p class="p-indent">网络标准RFC 1738规定了URL中只能使用英文字母、阿拉伯数字和某些标点符号，不能使用其他文字和符号。如果您需要翻译的文本里面出现了不在该规定范围内的字符（比如中文），需要通过URL encode将需要翻译的文本做URL编码才能发送HTTP请求。大部分编程语言都有现成的URL encode函数，具体使用方法可以针对您使用的编程语言自行搜索。</p>
<br/>
<p>3. 为什么我的请求总是返回错误码54001？</p>
<p class="p-indent">
54001表示签名错误，请检查您的签名生成方法是否正确。<br/>
应该对 appid+q+salt+密钥 拼接成的字符串做MD5得到32位小写的sign。确保要翻译的文本q为UTF-8编码。<br/>
注意在生成签名拼接 appid+q+salt+密钥 字符串时，q不需要做URL encode，在生成签名之后，发送HTTP请求之前才需要对要发送的待翻译文本字段q做URL encode。<br/>
如果您无法确认自己生成签名的结果是否正确，可以将您生成的签名结果和在<a href="http://app.baidu.com/yiten_md5" target="_blank">http://app.baidu.com/yiten_md5</a>中生成的常规md5加密-32位小写签名结果对比。</p>
</div>
</div>
</div>
</div>
2. 