# คำตอบแบบฝึกหัด 0.1 — How the Web Works

> เขียนด้วยคำพูดตัวเอง ห้าม copy จากบทเรียน · ติดตรงไหนขอ hint ได้

## 1. เส้นทางตั้งแต่พิมพ์ `https://google.com` กด Enter จนเห็นหน้าเว็บ

<!-- ตอบตรงนี้ อธิบายเหมือนเล่าให้เพื่อนที่ไม่ใช่ programmer ฟัง ครบทุกขั้น -->
เริ่มแรกเบราว์เซอร์จะแยกอ่าน URL แล้วไปถาม DNS เพื่อแปลงชื่อเว็บเป็น IP Address ครับ พอรู้ที่อยู่แล้วก็จะเริ่มสร้างการเชื่อมต่อผ่าน TCP ก่อน พอต่อติดปุ๊บก็เข้ารหัสความปลอดภัยด้วย TLS ทันที จากนั้นเบราว์เซอร์ถึงจะส่ง Request ไปขอข้อมูล พอเซิร์ฟเวอร์ส่ง Response กลับมาให้ เบราว์เซอร์ก็จะเอาข้อมูลนั้นมา Render โชว์เป็นหน้าเว็บให้เราดูครับ
## 2. DNS มีไว้ทำไม? ถ้าไม่มี DNS จะเข้าเว็บกันยังไง?

<!-- ตอบตรงนี้ -->
DNS แปลง ชื่อ เช่น www.google.com เป็น IP address ถ้าไม่มี ต้องพิม IP เข้าweb 197.***.***.***

## 3. `GET` กับ `POST` ต่างกันยังไง + ตัวอย่างจริงอย่างละ 1

<!-- ตอบตรงนี้ -->
get ขอดูข้อมูลนี้หน่อย หน้านี้ ส่วน post ส่งให้ แบบ ส่ง username password 

## 4. `404` กับ `500` ต่างกันตรงไหน เป็นความผิดของใคร?

<!-- ตอบตรงนี้ -->
404 user error 500 server error

## 5. HTML / CSS / JavaScript แต่ละตัวรับผิดชอบอะไรในหน้าเว็บ?

<!-- ตอบตรงนี้ -->
html โครงของเว็บ เป็นองประกอบของหน้าเว็บ
css เป็นการแต่งเติมสีสรรให้เว็ฐ
javascript เป็นการเพิ่ม การทำงานให้ แบบ ทำให้เว็บมีลูกเล่น มากขึ้น

---

## ภาคปฏิบัติ

### 6. DevTools → Network บนเว็บที่ชอบ 1 เว็บ

- เว็บที่ใช้: https://www.codecademy.com/
- ยิงกี่ request: 16
- status code ที่เห็น: 200
- มีตัวไหนไม่ใช่ 200 ไหม: ไม่มี

### 7. `curl -i` กับ 2 เว็บ (หาให้เจอ 1 เว็บที่ status ไม่ใช่ 200)

<!-- แปะ status line ที่ได้มาตรงนี้ -->

```
nut@nuts-MacBook-Air Claude_webdev_learn % curl -i https://github.com/asdfqwerzxcv123
HTTP/2 404
date: Wed, 08 Jul 2026 13:58:47 GMT
content-type: text/plain; charset=utf-8
vary: X-PJAX, X-PJAX-Container, Turbo-Visit, Turbo-Frame, X-Requested-With,Accept-Encoding, Accept, X-Requested-With
cache-control: no-cache
strict-transport-security: max-age=31536000; includeSubdomains; preload
x-frame-options: deny
x-content-type-options: nosniff
x-xss-protection: 0
referrer-policy: origin-when-cross-origin, strict-origin-when-cross-origin
content-security-policy: default-src 'none'; base-uri 'self'; connect-src 'self'; form-action 'self'; img-src 'self' data:; script-src 'self'; style-src 'unsafe-inline'
server: github.com
set-cookie: _gh_sess=Q2haRDY%2Bs5%2F3B%2Fh3Xv3vxSgwcdOr16Au%2Fzk0SPQtbBbW1SrkWrpkFMUAQqwlgEw4IUWCVCQqJlq4ll6%2FIP%2BlglvQEwTvZtNb3pgUplLoeCw1jBfX9mxNRnEaja%2FFNVR%2FPHcP%2BeIhZX9vGC4%2BounYRBg3BR7qmMJbA79W6mMlFh5JHtaVytgHX%2BLG6pWF%2BTKho39XoAT8fO%2FopCwGeYy9EXlogfihw0k3FigQIGBt3xriETaaUOMfoM5HCi0lsUrDOtBJpMCRMR2SYuje1wlWNQ%3D%3D--nZfPoT39R7MMcyJp--wV%2FR5xVDDbs7sqVjfWHDJA%3D%3D; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=GH1.1.681776328.1783519127; expires=Thu, 08 Jul 2027 13:58:47 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Thu, 08 Jul 2027 13:58:47 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
content-length: 9
x-github-request-id: C5B0:3038A0:77BA75:83765D:6A4E5797

Not Found%
```
nut@nuts-MacBook-Air Claude_webdev_learn % curl -i https://www.codedex.io/
HTTP/2 200
accept-ranges: bytes
access-control-allow-origin: *
age: 79422
cache-control: public, max-age=0, must-revalidate
content-disposition: inline
content-type: text/html; charset=utf-8
date: Wed, 08 Jul 2026 13:57:37 GMT
etag: "cd5ab7cce1311de14d22831e89d41721"
permissions-policy: camera=(), microphone=self
referrer-policy: origin-when-cross-origin
server: Vercel
strict-transport-security: max-age=63072000; includeSubDomains; preload
vary: RSC, Next-Router-State-Tree, Next-Router-Prefetch, Next-Url
x-content-type-options: nosniff
x-dns-prefetch-control: on
x-frame-options: SAMEORIGIN
x-matched-path: /en
x-vercel-cache: HIT
x-vercel-id: sin1::2t9xk-1783519057451-8e209831755b
x-xss-protection: 1; mode=block
content-length: 6598

<!DOCTYPE html><html lang="en"><head><meta property="og:site_name" content="Codédex"/><meta property="og:locale" content="en_US"/><meta charSet="UTF-8"/><meta name="viewport" content="width=device-width, initial-scale=1.0"/><link rel="icon" type="image/png" href="/images/favicon.png" sizes="96x96"/><link rel="icon" type="image/svg+xml" href="/images/favicon.svg"/><link rel="apple-touch-icon" sizes="180x180" href="/images/apple-touch-icon.png"/><title>Codédex | Start Your Coding Adventure ⋆˙⟡</title><link rel="canonical" href="https://www.codedex.io/"/><meta property="og:title" content="Codédex | Start Your Coding Adventure ⋆˙⟡"/><meta property="og:url" content="https://www.codedex.io/"/><meta property="og:image" content="https://www.codedex.io/images/landing-page-seo.png"/><meta property="og:image:width" content="1200"/><meta property="og:image:height" content="630"/><meta property="og:image:type" content="image/png"/><meta property="og:image:alt" content="Codédex | Start Your Coding Adventure ⋆˙⟡"/><meta property="og:description" content="Codédex is a new way to learn to code for kids and adults alike. Journey through the fantasy land of Python, HTML, CSS, or JavaScript, earn experience points (XP) to unlock new regions, and collect all the badges at your own pace. Start your adventure today."/><meta property="og:type" content="website"/><meta property="twitter:image" content="https://www.codedex.io/images/landing-page-seo.png"/><meta name="twitter:image:alt" content="Codédex | Start Your Coding Adventure ⋆˙⟡"/><meta name="twitter:title" content="Codédex | Start Your Coding Adventure ⋆˙⟡"/><meta name="twitter:description" content="Codédex is a new way to learn to code for kids and adults alike. Journey through the fantasy land of Python, HTML, CSS, or JavaScript, earn experience points (XP) to unlock new regions, and collect all the badges at your own pace. Start your adventure today."/><meta name="twitter:card" content="summary_large_image"/><meta name="twitter:site" content="@codedex_io"/><meta name="twitter:creator" content="@codedex_io"/><meta name="description" content="Codédex is a new way to learn to code for kids and adults alike. Journey through the fantasy land of Python, HTML, CSS, or JavaScript, earn experience points (XP) to unlock new regions, and collect all the badges at your own pace. Start your adventure today."/><script type="application/ld+json">{"@context":"https://schema.org","@type":"WebSite","name":"Codédex","url":"https://www.codedex.io/"}</script><script type="application/ld+json">{"@context":"https://schema.org","@type":"EducationalOrganization","name":"Codédex","url":"https://www.codedex.io","logo":"https://www.codedex.io/images/favicon.png","description":"Learn to code with interactive courses in Python, HTML, CSS, JavaScript and more","sameAs":["https://twitter.com/codedex_io","https://github.com/codedex-io"],"contactPoint":{"@type":"ContactPoint","contactType":"customer support","availableLanguage":["English"]}}</script><script type="application/ld+json" id="rich-seo-breadcrumbs">{"@context":"https://schema.org","@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"Codédex | Start Your Coding Adventure ⋆˙⟡","item":"https://www.codedex.io/"}]}</script><meta name="next-head-count" content="29"/><meta http-equiv="content-language" content="en-US"/><noscript><img height="1" width="1" style="display:none" src="https://www.facebook.com/tr?id=1694850878596759&amp;ev=PageView&amp;noscript=1" alt=""/></noscript><link data-next-font="" rel="preconnect" href="/" crossorigin="anonymous"/><link rel="preload" href="/_next/static/css/0c699764b603f01b.css" as="style" crossorigin=""/><link rel="stylesheet" href="/_next/static/css/0c699764b603f01b.css" crossorigin="" data-n-g=""/><noscript data-n-css=""></noscript><script defer="" crossorigin="" nomodule="" src="/_next/static/chunks/polyfills-c67a75d1b6f99dc8.js"></script><script src="/_next/static/chunks/webpack-3e4ee0118ace7a77.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/framework-60bf45134ade75bd.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/main-c356d69e8cb2c6e7.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/pages/_app-00e4573a93a37df1.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/9280-a866da9300f61cf4.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/5459-eb8692f6862b910a.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/3037-4a3679989fe55176.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/4121-ae9e88aa97e784b8.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/6961-9e8a93e5c5a992ad.js" defer="" crossorigin=""></script><script src="/_next/static/chunks/pages/index-7807fd1c2c3416fd.js" defer="" crossorigin=""></script><script src="/_next/static/PYAJVDhPKU0FErHkMvYuE/_buildManifest.js" defer="" crossorigin=""></script><script src="/_next/static/PYAJVDhPKU0FErHkMvYuE/_ssgManifest.js" defer="" crossorigin=""></script><style data-styled="" data-styled-version="5.3.11"></style></head><body><div id="__next"><link rel="preconnect" href="https://fonts.gstatic.com"/><link rel="preload" href="/fonts/Hack-Regular.ttf" as="font" crossorigin=""/><link rel="preload" href="/fonts/pixelgrid-squarebolds.woff" as="font" crossorigin=""/><link rel="preload" href="/fonts/pixelgrid-squareboldm.woff" as="font" crossorigin=""/><link rel="preload" href="/fonts/pixelgrid-squareboldxl.woff" as="font" crossorigin=""/></div><script id="__NEXT_DATA__" type="application/json" crossorigin="">{"props":{"pageProps":{"metatags":{"title":"Codédex | Start Your Coding Adventure ⋆˙⟡","description":"Codédex is a new way to learn to code for kids and adults alike. Journey through the fantasy land of Python, HTML, CSS, or JavaScript, earn experience points (XP) to unlock new regions, and collect all the badges at your own pace. Start your adventure today.","image":"https://www.codedex.io/images/landing-page-seo.png","og":{"type":"website","url":"https://www.codedex.io/"},"breadCrumbs":[{"@type":"ListItem","position":1,"name":"Codédex | Start Your Coding Adventure ⋆˙⟡","item":"https://www.codedex.io/"}],"twitter":{"card":"summary_large_image","site":"@codedex_io","creator":"@codedex_io"}}},"__N_SSG":true},"page":"/","query":{},"buildId":"PYAJVDhPKU0FErHkMvYuE","isFallback":false,"gsp":true,"locale":"en","locales":["en"],"defaultLocale":"en","scriptLoader":[]}</script></body></html>%