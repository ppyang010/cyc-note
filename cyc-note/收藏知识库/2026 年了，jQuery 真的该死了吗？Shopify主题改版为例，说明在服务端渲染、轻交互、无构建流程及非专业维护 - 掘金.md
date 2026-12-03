[2026 年了，jQuery 真的该死了吗？Shopify主题改版为例，说明在服务端渲染、轻交互、无构建流程及非专业维护 - 掘金](https://juejin.cn/post/7713867505236508706) 

 ![](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/4c895949809942acb99e32f3b1203e53~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgRXJwYW5PbWVy:q75.awebp?rk3s=f64ab15b&x-expires=1796700335&x-signature=G5HFavyCS3qaOVuCpucDx4UXgL0%3D)

上个月我们接了一个独立站的改版需求，`Shopify` 主题，核心是商品详情页：变体切换、加购、购物车抽屉、库存提示，再加几个营销模块。

技术方案评审那天，我在文档里写了一行：**交互层使用 `jQuery`，不引入 `React`。** 

文档发到群里之后，一个同事直接回了个表情包😑

![](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/a1b56578867e4304b670b20afb382016~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgRXJwYW5PbWVy:q75.awebp?rk3s=f64ab15b&x-expires=1796700335&x-signature=noEWA6318gLIzV53X62eir9dtts%3D)

另一个私聊我，问我是不是最近太累了。最绝的是组里一个 00 后，很认真地问：**`jQuery` 是 `$` 开头的那个吗？我只在面试题里见过。** 

我没急着解释，先让他们把 `React` 方案的数字算出来。

* * *

### 先看页面长什么样

`Shopify` 主题的页面是 `Liquid` 模板在服务端渲染好的。商品标题、价格、图片、变体选项、`SEO` 结构化数据，全部是现成的 `HTML`，浏览器拿到就能看。

前端要做的事情是：

![](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/5481a92c68574fbd9815bb98d458cb45~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgRXJwYW5PbWVy:q75.awebp?rk3s=f64ab15b&x-expires=1796700335&x-signature=1FUxCjzloxVQ1xDBtsZQ8%2FOGxjI%3D)

这些全是**对已有 `HTML` 的增强**，不是从零渲染一个页面。

同事给出的 `React` 方案：用 `Vite` 打包几个 `React` 岛组件，挂载到主题里。为了不出现闪烁，变体区域和购物车要在客户端重新渲染一遍，数据从 `Liquid` 里用 `JSON` 塞进页面。

方案本身没毛病，但算下来有三个问题：

#### 体积

`react` + `react-dom` 压缩后 40 多 KB，加上业务代码和状态管理，商品页多出 120 KB 左右的 `JS`。我们的用户大量来自东南亚和中东，移动端中低端安卓机占比很高。商品页的 `LCP` 和 `INP` 直接影响广告质量分和转化率，这 120 KB 不是白给的。

#### 双份渲染

服务端已经用 `Liquid` 渲染了一份变体区域，客户端 `React` 再渲染一份。两份模板要保持一致，价格格式化、多币种、多语言逻辑得写两遍。运营在主题编辑器里改了个区块配置，`React` 那边不一定能同步上。

#### 维护者

这个站上线后，日常维护是运营同学加一个外包，改改文案、调调区块、偶尔加个小功能。他们直接在 `Shopify` 后台的代码编辑器里改文件，**没有构建流程**。上 `React` 意味着每次改动都得找我们组打包发布。

算完这三笔账，群里安静了不少 🤔。

* * *

### 那为什么不直接写原生 JS

这是评审会上被问得最多的问题，也是最有道理的问题。

说实话，原生 `DOM API` 现在完全够用。`querySelector`、`fetch`、`classList`、事件委托，`Shopify` 官方的 `Dawn` 主题就是用原生 `JS` 加 `Web Components` 写的，写得很漂亮。

我选 `jQuery` 的理由很现实：**这个主题的第三方生态已经离不开它了。** 

我们装了 7 个 `Shopify App`，评价、订阅、捆绑销售、尺码表，打开页面一看，其中 4 个会自己注入 `jQuery`。页面上本来就躺着一份 `jQuery`，我再写一套原生的事件和动画工具函数，反而是重复造轮子。另外外包和运营都看得懂 `jQuery`，交接成本几乎为零。

* * *

### 实际代码长什么样

用 `jQuery` 不代表写成 2012 年的样子。下面是变体切换和加购的核心逻辑，几个关键点都在注释里：

```javascript

(function ($) {
  'use strict';

  
  const NS = '.productForm';

  function initProductForm(root) {
    const $root = $(root);
    
    const product = JSON.parse($root.find('[data-product-json]').text());
    const moneyFormat = $root.data('money-format');

    let pendingAdd = null; 

    function findVariant(options) {
      return product.variants.find((v) =>
        v.options.every((opt, i) => opt === options[i])
      );
    }

    function render(variant) {
      const $btn = $root.find('[data-add-to-cart]');

      if (!variant) {
        $btn.prop('disabled', true).text($btn.data('text-unavailable'));
        return;
      }

      
      
      $root.find('[data-price]').text(formatMoney(variant.price, moneyFormat));
      $root.find('[data-variant-id]').val(variant.id);
      $btn
        .prop('disabled', !variant.available)
        .text(variant.available ? $btn.data('text-add') : $btn.data('text-soldout'));

      if (variant.featured_media) {
        $(document).trigger('product:media-change', [variant.featured_media.id]);
      }

      
      const url = new URL(window.location.href);
      url.searchParams.set('variant', variant.id);
      window.history.replaceState({}, '', url.toString());
    }

    
    $root.on('change' + NS, '[data-option-input]', function () {
      const options = $root
        .find('[data-option-group]')
        .map((_, group) => $(group).find('input:checked').val())
        .get();
      render(findVariant(options));
    });

    $root.on('submit' + NS, 'form[action$="/cart/add"]', function (e) {
      e.preventDefault();
      const $btn = $root.find('[data-add-to-cart]');

      
      if (pendingAdd) pendingAdd.abort();

      $btn.prop('disabled', true).addClass('is-loading');

      pendingAdd = $.ajax({
        url: '/cart/add.js',
        method: 'POST',
        dataType: 'json',
        data: $(this).serialize(),
        timeout: 10000,
      })
        .done((item) => {
          $(document).trigger('cart:item-added', [item]);
        })
        .fail((xhr, status) => {
          if (status === 'abort') return; 
          
          const msg = xhr.responseJSON?.description || $root.data('text-error');
          $root.find('[data-form-error]').text(msg).prop('hidden', false);
        })
        .always((_, status) => {
          if (status === 'abort') return;
          pendingAdd = null;
          $btn.prop('disabled', false).removeClass('is-loading');
        });
    });

    
    return function destroy() {
      if (pendingAdd) pendingAdd.abort();
      $root.off(NS);
    };
  }

  
  const instances = new WeakMap();

  function mount(container) {
    $(container).find('[data-product-form]').each(function () {
      instances.set(this, initProductForm(this));
    });
  }

  function unmount(container) {
    $(container).find('[data-product-form]').each(function () {
      instances.get(this)?.();
      instances.delete(this);
    });
  }

  $(function () { mount(document); });

  
  
  $(document)
    .on('shopify:section:load', (e) => mount(e.target))
    .on('shopify:section:unload', (e) => unmount(e.target));
})(window.jQuery);

```

整个商品页的交互代码压缩后 6 KB 左右，加上页面上本来就有的 `jQuery`，新增成本几乎可以忽略。上线后商品页移动端 `LCP` 比旧版快了 0.6 秒，`INP` 稳定在 150ms 以内。

* * *

### 用 jQuery 要躲开的几个坑

`jQuery` 被骂了这么多年，不全是冤枉的。真要用，下面几件事得提前处理。

#### 多版本冲突

前面说了 4 个 `App` 都会注入 `jQuery`，版本还不一样，有 1.x 有 3.x。后加载的会覆盖 `window.$`，你写的插件可能挂在一个版本上，调用的时候已经换成另一个了。

我们的做法是主题自己加载固定版本，立刻用 `noConflict` 拿一个私有引用，业务代码只用这个引用：

```html

<script src="{{ 'jquery-3.7.1.min.js' | asset_url }}"></script>
<script>
  
  window.ThemeJQ = jQuery.noConflict(true);
</script>

```

然后把业务文件最后一行的 `window.jQuery` 换成 `window.ThemeJQ`。

#### `.html()` 是 XSS 的高发区

`jQuery` 时代大量 XSS 漏洞，都来自 `$(el).html(userInput)` 和 `$(userInput)` 这种写法。商品标题、评价内容、优惠码这些字段，都可能被后台账号或者第三方 `App` 写进奇怪的东西。

团队规范很简单：**动态内容一律 `.text()`**，确实需要插入结构的，用模板克隆 `<template>` 节点再填 `textContent`。`Code Review` 时搜一下 `.html(`，每一处都要说明数据来源。

#### 状态一复杂，就该换

`jQuery` 适合的是**状态少、分散、生命周期短**的交互。我们这个商品页，状态就是当前选中的变体和购物车数量，两个模块之间用自定义事件通信，完全够用。

但如果需求变成：多步骤定制商品、实时预览、几十个联动字段、撤销重做。这时候还用 `jQuery` 手动同步 `DOM`，代码很快会失控。那种场景该上 `React` 或 `Vue` 就上，只在那一个区块挂载，别犹豫。

* * *

上线一个月后，当初发表情包的同事跑来问我，营销活动页能不能也这么写。我说可以，但后台那个订单管理系统，还是老老实实用 `React`。

`jQuery` 当然不是什么值得追捧的技术，它的问题大家都清楚。但一个技术该不该用，看的是页面形态、团队、维护者和性能预算，不是看它发布于哪一年。

服务端渲染的内容站、电商主题、营销页，要的是增强；后台系统、复杂编辑器、重交互应用，要的是渲染。把这两件事分清楚，大部分选型争论都不用吵。

你们现在的项目里，还有 `jQuery` 吗？😃

* * *

喜欢我的文章，也欢迎关注我的微信公众号：【前端技术官】。

主要分享：**前端架构 · AI 编程 · 职场认知 · 开发者成长**

![](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/882fa1aaea724331aac4defa8c3c1ae7~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgRXJwYW5PbWVy:q75.awebp?rk3s=f64ab15b&x-expires=1796700335&x-signature=EtALQJJ84R62eJ5ZGjppXDmg1Ok%3D)

**微信扫码关注** 👆

不定期更新，不刷屏，聊点真正有用的干货。