<h2>seajs.config</h2>
<p>可以对 Sea.js 进行配置，让模块编写、开发调试更方便。<p>
> `seajs.config({`
> `// 别名配置`
> `alias: {`
>     `'es5-safe': 'gallery/es5-safe/0.9.3/es5-safe',`
>      `'json': 'gallery/json/1.0.2/json',`
>      `'jquery': 'jquery/jquery/1.10.1/jquery'`
>    `},`

>    `// 路径配置`
>    `paths: {`
>      `'gallery': 'https://a.alipayobjects.com/gallery'`
>    `},`

>    `// 变量配置```
>    `vars: {`
>      `'locale': 'zh-cn'`
>    `},`

>    `// 映射配置`
>    `map: [`
>      `['http://example.com/js/app/', 'http://localhost/js/app/']`
>    `],`

>    `// 预加载项`
>    `preload: [`
>      `Function.prototype.bind ? '' : 'es5-safe',`
>      `this.JSON ? '' : 'json'`
>    `],`

>    `// 调试模式`
>    `debug: true,`

>    `// Sea.js 的基础路径`
>    `base: 'http://example.com/path/to/base/',`

>    `// 文件编码```
>    `charset: 'utf-8'`
>  `});`

 <p>alias：当<strong><i>模块标识</i></strong>很长时，用来简化之；<p>
 <p>paths：当<i>目录</i>比较深，或需要跨目录调用模块时，可以使用 paths 来简化书写<p>