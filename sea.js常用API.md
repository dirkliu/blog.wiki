<h2>seajs.config</h2>
<p>可以对 Sea.js 进行配置，让模块编写、开发调试更方便。多次配置自动合并<p>
<pre>seajs.config({

  <span class="pl-c">// 别名配置</span>
  alias<span class="pl-k">:</span> {
    <span class="pl-s"><span class="pl-pds">'</span>es5-safe<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>gallery/es5-safe/0.9.3/es5-safe<span class="pl-pds">'</span></span>,
    <span class="pl-s"><span class="pl-pds">'</span>json<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>gallery/json/1.0.2/json<span class="pl-pds">'</span></span>,
    <span class="pl-s"><span class="pl-pds">'</span>jquery<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>jquery/jquery/1.10.1/jquery<span class="pl-pds">'</span></span>
  },

  <span class="pl-c">// 路径配置</span>
  paths<span class="pl-k">:</span> {
    <span class="pl-s"><span class="pl-pds">'</span>gallery<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>https://a.alipayobjects.com/gallery<span class="pl-pds">'</span></span>
  },

  <span class="pl-c">// 变量配置</span>
  vars<span class="pl-k">:</span> {
    <span class="pl-s"><span class="pl-pds">'</span>locale<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>zh-cn<span class="pl-pds">'</span></span>
  },

  <span class="pl-c">// 映射配置</span>
  map<span class="pl-k">:</span> [
    [<span class="pl-s"><span class="pl-pds">'</span>http://example.com/js/app/<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>http://localhost/js/app/<span class="pl-pds">'</span></span>]
  ],

  <span class="pl-c">// 预加载项</span>
  preload<span class="pl-k">:</span> [
    <span class="pl-c1">Function</span>.<span class="pl-c1">prototype</span>.bind <span class="pl-k">?</span> <span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span> <span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>es5-safe<span class="pl-pds">'</span></span>,
    <span class="pl-v">this</span>.JSON <span class="pl-k">?</span> <span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span> <span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>json<span class="pl-pds">'</span></span>
  ],

  <span class="pl-c">// 调试模式</span>
  debug<span class="pl-k">:</span> <span class="pl-c1">true</span>,

  <span class="pl-c">// Sea.js 的基础路径</span>
  base<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>http://example.com/path/to/base/<span class="pl-pds">'</span></span>,

  <span class="pl-c">// 文件编码</span>
  charset<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>utf-8<span class="pl-pds">'</span></span>
});</pre>
<p>alias：当<strong><i>模块标识</i></strong>很长时，用来简化之；<p>
<p>paths：当<i>目录</i>比较深，或需要跨目录调用模块时，可以使用 paths 来简化书写<p>
<p>vars:用来配置模块变量：有些场景下，模块路径在运行时才能确定，这时可以使用 vars 变量来配置。vars 配置的是模块标识中的变量值，在模块标识中用 {key} 来表示变量。</p>
<p>map:模块路径映射：该配置可对模块路径进行映射修改，可用于路径转换、在线调试等。</p>
<p>preload:模块预加载：可以在普通模块加载前，提前加载并初始化好指定模块。</p>
<p>debug:值为 true 时，加载器不会删除动态插入的 script 标签。插件也可以根据 debug 配置，来决策 log 等信息的输出。</p>
<p>base:Sea.js 在解析顶级标识时，会相对 base 路径来解析。详情请参阅<strong><i>模块标识</i></strong></p>
<p>charset:获取模块文件时，script 或 link标签的 charset 属性。 默认是 utf-8</p>
<p><b>配置文件：配置可以直接写在 html 页面上，也可以独立出来成为一个文件。</b></p>

<h2>seajs.use</h2>
<p>用来在页面中加载一个或多个模块。</p>
<pre><span class="pl-c">// // 并发加载模块 a 和模块 b，并在都加载完成时，执行指定回调</span>
seajs.use([<span class="pl-s"><span class="pl-pds">'</span>./a<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>./b<span class="pl-pds">'</span></span>], <span class="pl-k">function</span>(<span class="pl-smi">a</span>, <span class="pl-smi">b</span>) {
  a.init();
  b.init();
});</pre>
<p><b>注意：seajs.use 与 DOM ready 事件没有任何关系。如果某些操作要确保在 DOM ready 后执行，需要使用 jquery 等类库来保证，比如：</b>
<pre>seajs.use([<span class="pl-s"><span class="pl-pds">'</span>jquery<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>./main<span class="pl-pds">'</span></span>], <span class="pl-k">function</span>(<span class="pl-smi">$</span>, <span class="pl-smi">main</span>) {
  $(<span class="pl-c1">document</span>).ready(<span class="pl-k">function</span>() {
    main.init();
  });
});</pre></p>

<h2>define</h2>
<h2>require</h2>