---
date: 2026-12-04
categories:
  - 练习
  - 信息安全
---
# Pikachu练习平台- CSRF
## CSRF(跨站请求伪造)概述
1. Cross-site request forgery 简称为“CSRF”，在CSRF的攻击场景中攻击者会伪造一个请求（这个请求一般是一个链接），然后欺骗目标用户进行点击，用户一旦点击了这个请求，整个攻击就完成了。所以CSRF攻击也成为"one click"攻击。 很多人搞不清楚CSRF的概念，甚至有时候会将其和XSS混淆,更有甚者会将其和越权问题混为一谈,这都是对原理没搞清楚导致的。
这里列举一个场景解释一下，希望能够帮助你理解。
2. 场景需求：
小黑想要修改大白在购物网站tianxiewww.xx.com上填写的会员地址。
先看下大白是如何修改自己的密码的：
登录---修改会员信息，提交请求---修改成功。
所以小黑想要修改大白的信息，他需要拥有：1，登录权限 2，修改个人信息的请求。
但是大白又不会把自己xxx网站的账号密码告诉小黑，那小黑怎么办？
- 于是他自己跑到www.xx.com上注册了一个自己的账号，然后修改了一下自己的个人信息（比如：E-mail地址），他发现修改的请求是：
【http://www.xxx.com/edit.php?email=xiaohei@88.com&Change=Change】
- 于是，他实施了这样一个操作：把这个链接伪装一下，在小白登录xxx网站后，欺骗他进行点击，小白点击这个链接后，个人信息就被修改了,小黑就完成了攻击目的。
为啥小黑的操作能够实现呢。有如下几个关键点：
3. www.xxx.com这个网站在用户修改个人的信息时没有过多的校验，导致这个请求容易被伪造;
- 因此，我们判断一个网站是否存在CSRF漏洞，其实就是判断其对关键信息（比如密码等敏感信息）的操作(增删改)是否容易被伪造。
4. 小白点击了小黑发给的链接，并且这个时候小白刚好登录在购物网上;
- 如果小白安全意识高，不点击不明链接，则攻击不会成功，又或者即使小白点击了链接，但小白此时并没有登录购物网站，也不会成功。
- 因此，要成功实施一次CSRF攻击，需要“天时，地利，人和”的条件。
当然，如果小黑事先在xxx网的首页如果发现了一个XSS漏洞，则小黑可能会这样做： 欺骗小白访问埋伏了XSS脚本（盗取cookie的脚本）的页面，小白中招，小黑拿到小白的cookie，然后小黑顺利登录到小白的后台，小黑自己修改小白的相关信息。
- 所以跟上面比一下，就可以看出CSRF与XSS的区别：CSRF是借用户的权限完成攻击，攻击者并没有拿到用户的权限，而XSS是直接盗取到了用户的权限，然后实施破坏。
因此，网站如果要防止CSRF攻击，则需要对敏感信息的操作实施对应的安全措施，防止这些操作出现被伪造的情况，从而导致CSRF。比如：
- 对敏感信息的操作增加安全的token；
- 对敏感信息的操作增加安全的验证码；
- 对敏感信息的操作实施安全的逻辑流程，比如修改密码时，需要先校验旧密码等。

## CSRF（get）
1. 登录然后点修改信息，放行到
抓到目标包 ✅
`csrf_get_edit.php`，GET 方式，没有 CSRF token，带 Cookie，完全符合 Pikachu GET 型 CSRF 条件。

### 第一步：先放行这条包

点 `Forward`，确认页面上个人信息成功修改，证明这条 URL 本身是有效的。

完整 URL（你图里的）：

```
http://localhost:8080/pikachu/vul/csrf/csrfget/csrf_get.php
```

### 第二步：构造 CSRF 利用

方式 1｜直接链接测试（最简单）
保持浏览器还登录着 vince，新开标签页粘贴上面这条 URL，访问后刷新个人信息页，信息被篡改。

方式 2｜img 自动加载（CSRF 经典场景）
新建 `csrf_poc.html`

```
<!DOCTYPE html>
<html>
<body>
<img src="http://localhost:8080/pikachu/vul/csrf/csrfget/csrf_get_edit.php?sex=%E7%94%B7&phonenum=19999999999&add=%E4%B8%AD%E5%98%BD&email=520@qq.com&submit=submit" />
</body>
</html>
```

用**同一个浏览器（保持 vince 登录状态）**打开这个 html 文件，图片加载的同时自动发起修改请求。

方式 3｜自动提交表单 PoC

```
<form action="http://localhost:8080/pikachu/vul/csrf/csrfget/csrf_get_edit.php" method="get">
    <input name="sex" value="%E7%94%B7">
    <input name="phonenum" value="19999999999">
    <input name="add" value="%E4%B8%AD%E5%98%BD">
    <input name="email" value="520@qq.com">
    <input name="submit" value="submit">
</form>
<script>document.forms[0].submit()</script>
```

### 第三步：验证复现成功

回到靶场个人信息页面刷新，信息变成 payload 里的内容，实验完成。

### 容易失败的坑

1. 浏览器新开了别的浏览器：Cookie 不互通，必须同一个浏览器、同一个会话；
2. 会话过期：Pikachu 的 PHPSESSID 时效短，重新登录再测试；
3. 本地 html 跨站策略：新版 Chrome 有时候本地打开文件不会带上 Cookie，优先直接访问链接测试。

### 为什么会成功

满足三个条件：

1. **用户处于登录状态**：浏览器里保存了该网站的登录 Cookie（PHPSESSID）；
2. **修改接口只依赖 Cookie 识别身份**：接口 `csrf_get_edit.php` 没有额外校验：没有随机 CSRF Token、没有校验 Referer 来源、没有二次验证；
3. **请求可以被跨站触发**：GET 请求可以放在图片、链接里，用户访问攻击者页面时，浏览器自动带上 Cookie 发起请求，服务端就认为是用户本人发起的修改。

简单说：网站只认 Cookie，不确认这个请求是不是用户自己主动在本站提交的。

### 明明一条链接就能跑，为什么实验要求 Burp

链接本身就能实现攻击效果，Burp 不是 “让漏洞生效” 的必需品，而是**分析取证工具**：

1. **证明漏洞存在（实验报告核心）**
肉眼看页面看不到隐藏的请求头、Cookie、有没有 token。Burp 抓包可以截图证明：请求里没有 CSRF token、服务端没有校验来源，Cookie 被自动携带。这是实验的证据。
2. **确认请求结构**
分清哪个是登录包、主页包、真正修改数据的包，确认参数、请求方法。
3. **方便后续扩展测试**
如果是 POST 型 CSRF、需要修改请求头、测试 Referer 绕过、重放 payload，直接靠浏览器链接就做不到，Burp 的 Repeater、Proxy 可以反复调试。
4. **复现 + 验证防护效果**
你可以在 Burp 里手动删掉 Cookie、修改 Referer，观察服务端会不会拒绝，用来理解防护机制。


## CSRF（POST）

#### 步骤 1：先验证正常修改能不能成功

1. 浏览器访问 `http://localhost:8080/pikachu`，登录账号
2. 进入 csrf post 关卡，手动填写信息、提交修改
3. 用 Burp 抓下这条 POST 请求
   - 放到 Repeater 发送一次：
   ✅ Repeater 能改成功：后端本身没问题，问题在网页提交
   ❌ Repeater 也不行：Session 过期 / 数据库兼容（MYSQL_ASSOC）/ 参数写错

#### 步骤 2：记录抓包里全部 POST 参数

照着抓到的请求体，一字不差记下：
`sex、phonenum、add、email、submit` 以及对应值

#### 步骤 3：
1.写 CSRF 攻击页面（csrf.html）

在小皮->网站->管理->打开根目录，创建记事本命名为csrf.html（删掉txt后缀），写下以下内容，并访问网址（注意网址前部分与登录pikachu的网址前部分一样） `http://localhost:8080/csrf.html` 访问，不要双击本地文件

- 可以在文件里直接对应填入相应要修改的信息，然后点提交
```
<form action="目标php地址" method="POST">
    <input hidden name="sex" value="xxx">
    <input hidden name="phonenum" value="xxx">
    <input hidden name="add" value="xxx">
    <input hidden name="email" value="xxx">
    <input hidden name="submit" value="submit">
    <button>提交</button>
</form>
```
![](../../assets/img_31.png){ .glightbox }
2. 可以直接在Burp Suite中捕获的POST里直接修改要修改的内容然后在放行
#### 步骤 4：攻击流程（重点）

1. 同一浏览器标签页：重新登录 pikachu，保证 Cookie（PHPSESSID）有效
2. 新开标签，访问 `http://localhost:8080/csrf.html`
3. 点击提交按钮
4. 切回 pikachu 个人信息页面，刷新查看是否变更


## CSRF（token）
**规范实现的 CSRF Token 是防御普通 CSRF 的标准、有效方案（OWASP 推荐的同步令牌模式）；但不是万能保险，有前提和例外**[OWASP Chea...](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet?f_link_type=f_linkinlinenote&flow_extra=eyJkb2NfaWQiOiJhN2IwNWQyYzA5NWExOWI5LWUyMzA1NjgxODBjNTYxYjQiLCJpbmxpbmVfZGlzcGxheV9wb3NpdGlvbiI6MCwiZG9jX3Bvc2l0aW9uIjowfQ%3D%3D)。

### 在你这个 Pikachu 场景里

它是绑定 Session、随机、刷新就换新，后端校验是否一致：

- 它的 `set_token()` 是写在页面渲染流程里：**只要访问这个编辑页面（刷新、提交之后跳转回来）就会生成新 token**，不是 “提交成功那一刻单独换”，效果上就是：提交 → 刷新页面 → 拿到新 token，旧的失效；就算提交校验失败，重新加载页面也会换新 token。
- 跨站恶意页面不能拿到这个 token（同源策略限制），写死 token 的静态攻击页面直接失效；
- 删掉 token、乱改 token 值提交 → 请求被拦截；
- 所以：**简单 CSRF 攻击被挡住了**，和你前面无 token 的 get/post 关卡形成对比。

### 什么时候防御会失效

1. **同域存在 XSS**：脚本在本域执行，可以读出页面里的 token，再带上它发起请求，token 防御直接被绕过；
2. 实现写得烂：token 固定、可预测、不和用户 Session 绑定、后端根本没做校验；
3. 其他特殊绕过：校验逻辑缺陷、缓存返回旧 token、子域可控等；
4. 它只防 CSRF，不防别的漏洞（XSS、越权等）。

### 补充

工程上一般会叠加多层防护：CSRF Token + SameSite Cookie + Origin / Referer 校验，纵深防御。

































































































