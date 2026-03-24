<div dir="rtl">

# 📖 قاموس المصطلحات

> شرح المصطلحات التقنية المستخدمة في التوثيق

⚠️ **ملاحظة:** المصطلحات التقنية بتفضل بالإنجليزي زي ما هي. القاموس ده بيشرح المصطلح مش بيترجمه.

---

## الفهرس السريع

- [مصطلحات HTTP والبروتوكولات](#-مصطلحات-http-والبروتوكولات)
- [مصطلحات Bruno](#-مصطلحات-bruno)
- [مصطلحات Authentication](#-مصطلحات-authentication)
- [مصطلحات Variables](#-مصطلحات-variables)
- [مصطلحات Scripting](#-مصطلحات-scripting)
- [مصطلحات Testing](#-مصطلحات-testing)
- [مصطلحات GraphQL](#-مصطلحات-graphql)
- [مصطلحات gRPC](#-مصطلحات-grpc)
- [مصطلحات WebSocket](#-مصطلحات-websocket)
- [مصطلحات SOAP](#-مصطلحات-soap)
- [مصطلحات Git والتعاون](#-مصطلحات-git-والتعاون)
- [مصطلحات CLI و CI/CD](#-مصطلحات-cli-و-cicd)
- [مصطلحات الأمان وإدارة الأسرار](#-مصطلحات-الأمان-وإدارة-الأسرار)
- [مصطلحات OpenAPI](#-مصطلحات-openapi)
- [مصطلحات عامة في البرمجة](#-مصطلحات-عامة-في-البرمجة)

---

## 🌐 مصطلحات HTTP والبروتوكولات

| المصطلح | الشرح |
|---------|-------|
| **API** (Application Programming Interface) | واجهة بتسمح لبرنامج يتكلم مع برنامج تاني. تخيلها زي الويتر بين الزبون والمطبخ |
| **REST** (Representational State Transfer) | أسلوب تصميم APIs بيعتمد على HTTP methods والـ URLs. الأكثر انتشاراً |
| **Request** | الطلب اللي بتبعته للـ server - فيه URL و method و headers و body |
| **Response** | الرد اللي بيرجعلك من الـ server - فيه status code و headers و body |
| **Endpoint** | العنوان (URL) الكامل اللي بتبعتله الـ request. مثال: `https://api.example.com/users` |
| **Base URL** | الجزء الثابت من الـ URL. مثال: `https://api.example.com` |
| **HTTP Method** | نوع العملية اللي عايز تعملها (GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS) |
| **GET** | جلب بيانات من الـ server بدون تعديل حاجة |
| **POST** | إرسال بيانات جديدة للـ server عشان يحفظها |
| **PUT** | تعديل بيانات موجودة بالكامل - بتبعت كل الحقول |
| **PATCH** | تعديل جزء من بيانات موجودة - بتبعت الحقول المتغيرة بس |
| **DELETE** | حذف بيانات من الـ server |
| **HEAD** | زي GET بالظبط بس بدون body في الـ response - بيرجع الـ headers بس |
| **OPTIONS** | بيسأل الـ server: إيه الـ methods المسموح بيها على الـ endpoint ده |
| **Header** | معلومات إضافية بتتبعت مع الـ request أو الـ response. زي `Content-Type` و `Authorization` |
| **Body** | المحتوى الأساسي اللي بتبعته مع الـ request (في POST/PUT/PATCH) أو اللي بيرجعلك في الـ response |
| **Payload** | البيانات الفعلية اللي بتتبعت في الـ body |
| **Status Code** | رقم بيوضح نتيجة الـ request |
| **2xx** | نجاح - الـ request اتنفذ بنجاح |
| **200 OK** | الطلب نجح وفيه بيانات في الرد |
| **201 Created** | العنصر الجديد اتعمل بنجاح |
| **204 No Content** | نجح بس مفيش بيانات في الرد (زي بعد DELETE) |
| **3xx** | تحويل - الـ resource اتنقل لمكان تاني |
| **301 Moved Permanently** | الـ URL اتغير نهائياً |
| **304 Not Modified** | البيانات مش اتغيرت من آخر مرة - استخدم الـ cache |
| **4xx** | خطأ من جانب العميل (client error) |
| **400 Bad Request** | الـ request فيه مشكلة - بيانات ناقصة أو غلط |
| **401 Unauthorized** | مش مسجل دخول - محتاج authentication |
| **403 Forbidden** | مسجل دخول بس مش مصرحلك توصل للـ resource ده |
| **404 Not Found** | الـ endpoint أو الـ resource مش موجود |
| **422 Unprocessable Entity** | البيانات وصلت بس مش صالحة (validation error) |
| **429 Too Many Requests** | بعتت طلبات كتير - rate limit |
| **5xx** | خطأ من جانب السيرفر (server error) |
| **500 Internal Server Error** | حصل خطأ في الـ server |
| **502 Bad Gateway** | الـ server الوسيط مش قادر يوصل للـ server الأساسي |
| **503 Service Unavailable** | الـ server مش متاح حالياً (maintenance أو overload) |
| **Query Parameter** | بيانات بتتبعت في الـ URL بعد علامة `?`. مثال: `?page=2&limit=10` |
| **Path Parameter** | جزء متغير في الـ URL. مثال: `/users/{id}` - الـ `{id}` ده path parameter |
| **Content-Type** | header بيقول نوع البيانات. مثال: `application/json` أو `multipart/form-data` |
| **JSON** (JavaScript Object Notation) | صيغة بيانات خفيفة - الأكثر استخداماً في APIs |
| **XML** (Extensible Markup Language) | صيغة بيانات بتستخدم tags - أقدم من JSON |
| **Form Data** | بيانات بتتبعت بصيغة form - `key=value&key2=value2` |
| **Multipart Form Data** | بيتستخدم لرفع ملفات مع بيانات نصية في نفس الـ request |
| **URL Encoding** | تحويل الأحرف الخاصة في الـ URL لصيغة آمنة. مثال: المسافة بتبقى `%20` |
| **HTTPS** | HTTP مشفر بـ SSL/TLS - كل البيانات بتتشفر قبل ما تتبعت |
| **SSL/TLS** | بروتوكول تشفير بيأمّن الاتصال بين العميل والـ server |
| **CORS** (Cross-Origin Resource Sharing) | آلية أمان في الـ browser بتمنع الطلبات من domain مختلف. مش بتأثر على Bruno لأنه مش browser |
| **Timeout** | المدة القصوى اللي Bruno بيستنى فيها الرد قبل ما يعتبره فشل |
| **Redirect** | لما الـ server يقولك: الـ resource اللي بتدور عليه في URL تاني |
| **Rate Limiting** | الـ server بيحدد عدد الطلبات المسموح بيها في فترة زمنية معينة |
| **Proxy** | server وسيط بيمر من خلاله الـ request قبل ما يوصل للـ server الأساسي |
| **Cookie** | بيانات صغيرة الـ server بيحفظها عند العميل وبتتبعت مع كل request |
| **Cache** | نسخة محفوظة من البيانات عشان الطلبات الجاية تبقى أسرع |
| **Latency** | الوقت من لحظة إرسال الـ request لحد ما أول byte من الـ response يوصل |
| **Response Time** | الوقت الكلي من إرسال الـ request لحد ما كل الـ response يوصل |

---

## 🟠 مصطلحات Bruno

| المصطلح | الشرح |
|---------|-------|
| **Workspace** | المساحة الرئيسية في Bruno - فولدر على جهازك فيه كل الـ collections بتاعتك |
| **Collection** | مجموعة requests منظمة مع بعض في فولدر واحد. كل collection عبارة عن فولدر حقيقي على جهازك |
| **Folder** | تنظيم الـ requests جوه الـ collection في مجلدات فرعية |
| **Request** | طلب API واحد محفوظ كملف `.bru` |
| **Bru File** | ملف بصيغة `.bru` - صيغة Bruno الخاصة اللي بيحفظ فيها الـ requests. ملف نصي عادي تقدر تقرأه |
| **Bru Language** | لغة الـ markup اللي Bruno بيستخدمها في ملفات `.bru` - بسيطة وقابلة للقراءة |
| **Collection Runner** | أداة بتشغّل كل الـ requests في الـ collection مرة واحدة بالترتيب |
| **Runner** | اختصار لـ Collection Runner |
| **Environment** | مجموعة متغيرات لبيئة معينة. مثال: `Development` فيه `baseUrl = localhost`، `Production` فيه `baseUrl = api.example.com` |
| **Sandbox** | البيئة المعزولة اللي بيشتغل فيها الـ JavaScript في Bruno. فيه نوعين: Safe و Developer |
| **Safe Mode** | وضع الـ sandbox الافتراضي - الـ scripts بتشتغل في بيئة محدودة وآمنة |
| **Developer Mode** | وضع الـ sandbox المتقدم - بيسمح بـ `require()` ووصول أوسع للنظام. تفعيله: `--sandbox=developer` |
| **Pre-request Script** | كود JavaScript بيشتغل **قبل** ما الـ request يتبعت |
| **Post-response Script** | كود JavaScript بيشتغل **بعد** ما الـ response يوصل |
| **Assertion** | شرط بتحطه عشان تتأكد إن الـ response صح. مثال: `res.status equals 200` |
| **OpenCollection** | صيغة YAML جديدة من Bruno (v3.0.0+) كبديل لصيغة `.bru` |
| **Code Generator** | ميزة في Bruno بتحوّل الـ request لكود جاهز (cURL, JavaScript, Python, إلخ) |

---

## 🔐 مصطلحات Authentication

| المصطلح | الشرح |
|---------|-------|
| **Authentication** | إثبات هويتك - إنت مين؟ |
| **Authorization** | إيه اللي مسموحلك تعمله بعد ما تثبت هويتك |
| **Basic Auth** | أبسط نوع - بتبعت username و password مشفرين بـ Base64 في الـ header |
| **Bearer Token** | token بتبعته في header الـ `Authorization`. الشكل: `Bearer eyJhbGci...` |
| **Token** | نص مشفر بيثبت هويتك بدل ما تبعت username/password كل مرة |
| **API Key** | مفتاح فريد بتاخده من الـ API provider وبتبعته مع كل request عشان يعرفك |
| **OAuth 2.0** | بروتوكول مصادقة بيديك token مؤقت بدون ما تشارك الـ password بتاعك |
| **Authorization Code** | أشهر OAuth 2.0 flow - بيفتح صفحة login في الـ browser وبعد ما تسجل دخول بيرجعلك code |
| **Client Credentials** | OAuth 2.0 flow للـ server-to-server - مفيش user interaction |
| **Password Credentials** | OAuth 2.0 flow بتبعت username/password مباشرة - مش مستحسن |
| **Access Token** | الـ token اللي بتستخدمه فعلياً عشان توصل للـ API |
| **Refresh Token** | token بتستخدمه عشان تجدد الـ access token لما يـ expire |
| **Token Expiry** | لما الـ token يخلص صلاحيته ومحتاج تجدده |
| **Digest Auth** | زي Basic Auth بس أأمن - بيشفّر الـ password بـ MD5 hash قبل ما يتبعت |
| **Hawk Auth** | بروتوكول مصادقة بيستخدم HMAC - بديل لـ OAuth |
| **AWS Auth** | AWS Signature - مصادقة خاصة بـ Amazon Web Services |
| **JWT** (JSON Web Token) | token مشفر فيه بيانات المستخدم (claims). بيتكون من 3 أجزاء: header.payload.signature |
| **mTLS** (Mutual TLS) | مصادقة في الاتجاهين - الـ client والـ server بيتأكدوا من هوية بعض |
| **Client Certificate** | شهادة رقمية بتثبت هوية العميل (client) للـ server |
| **CA Certificate** | شهادة الجهة اللي أصدرت الشهادات الرقمية (Certificate Authority) |
| **SAML** (Security Assertion Markup Language) | بروتوكول SSO بيستخدم XML - شائع في الشركات الكبيرة |
| **SSO** (Single Sign-On) | تسجيل دخول مرة واحدة والوصول لكل التطبيقات |

---

## 📦 مصطلحات Variables

| المصطلح | الشرح |
|---------|-------|
| **Variable** | متغير بيحفظ قيمة معينة وبتقدر تستخدمه في أي مكان في الـ request |
| **Environment Variable** | متغير مربوط بـ environment معين (Dev, Staging, Production) |
| **Global Environment Variable** | متغير متاح في كل الـ collections مش بس collection واحد |
| **Collection Variable** | متغير نطاقه الـ collection كلها |
| **Folder Variable** | متغير نطاقه folder معين جوه الـ collection |
| **Request Variable** | متغير خاص بـ request واحد بس |
| **Runtime Variable** | متغير مؤقت بيتعمل بالـ script وبيختفي لما الـ session تخلص |
| **Process Environment Variable** | متغير من ملف `.env` على جهازك |
| **Prompt Variable** | متغير بيسألك عن قيمته وقت التشغيل. الشكل: `{{?Enter User ID}}` |
| **Interpolation** | استبدال اسم المتغير بقيمته. بتكتب `{{variableName}}` وBruno بيحط القيمة مكانه |
| **Variable Precedence** | ترتيب الأولوية لما نفس الاسم يكون موجود في أكتر من مستوى. Runtime أعلى حاجة |
| **Dynamic Variable** | متغير بيتولد تلقائي. مثال: `{{$randomEmail}}` بيطلع email عشوائي كل مرة |
| **Secret Variable** | متغير سري - بيتقنّع في الواجهة ومش بيتحفظ في الـ export |
| **DotEnv / .env** | ملف بيحفظ متغيرات على جهازك ومش بيتعمله git commit |

---

## ⚡ مصطلحات Scripting

| المصطلح | الشرح |
|---------|-------|
| **Script** | كود JavaScript بيشتغل قبل أو بعد الـ request |
| **req Object** | كائن JavaScript بيمثل الـ request - تقدر تقرأ أو تعدّل الـ URL والـ headers والـ body |
| **res Object** | كائن JavaScript بيمثل الـ response - تقدر تقرأ الـ status والـ body والـ headers |
| **bru Object** | كائن Bruno API - بيسمحلك تتحكم في المتغيرات والـ environments والـ runner |
| **Request Chaining** | ربط requests مع بعض - ناتج request بيتستخدم في الـ request اللي بعده |
| **bru.setVar()** | حفظ قيمة في runtime variable |
| **bru.getVar()** | قراءة قيمة من runtime variable |
| **bru.setEnvVar()** | تعديل قيمة environment variable |
| **bru.getEnvVar()** | قراءة قيمة environment variable |
| **bru.runRequest()** | تشغيل request تاني من جوه script |
| **bru.setNextRequest()** | تحديد الـ request اللي هيشتغل بعد الحالي في الـ runner |
| **bru.sleep()** | إيقاف التنفيذ مؤقتاً لعدد معين من الـ milliseconds |
| **bru.getProcessEnv()** | قراءة متغير من ملف `.env` |
| **bru.getSecretVar()** | قراءة متغير من secret manager (Vault, AWS, Azure) |
| **bru.interpolate()** | تحويل نص فيه `{{variables}}` للقيم الفعلية |
| **Sandwich Mode** | ترتيب تنفيذ الـ scripts: Collection → Folder → Request (pre) → Request → Request → Folder → Collection (post) |
| **Sequential Mode** | ترتيب تنفيذ الـ scripts: كل مستوى بيخلص قبل اللي بعده |
| **Inbuilt Library** | مكتبة JavaScript جاهزة في Bruno بدون ما تثبتها. زي: axios, chai, moment, uuid |
| **External Library** | مكتبة بتتاح في Developer Mode بس. زي: lodash, node-fetch, cheerio |
| **axios** | مكتبة HTTP client - بتعمل requests من جوه الـ scripts |
| **chai** | مكتبة assertions - بتستخدمها في كتابة الاختبارات |
| **moment** | مكتبة للتعامل مع التواريخ والأوقات |
| **uuid** | مكتبة لتوليد IDs فريدة عالمياً |
| **nanoid** | مكتبة لتوليد IDs فريدة أقصر من UUID |
| **crypto-js** | مكتبة تشفير - MD5, SHA256, AES, إلخ |
| **jsonwebtoken** | مكتبة للتعامل مع JWT tokens |
| **atob / btoa** | دوال Base64 encoding/decoding |

---

## ✅ مصطلحات Testing

| المصطلح | الشرح |
|---------|-------|
| **Test** | اختبار بيتأكد إن الـ API بيشتغل صح |
| **Test Script** | كود JavaScript بيختبر الـ response |
| **Assertion** | شرط لازم يتحقق عشان الاختبار ينجح |
| **Declarative Assertion** | اختبار من غير كود - بتختار الـ operator والقيمة من الواجهة |
| **equals** | الـ assertion بتنجح لما القيمتين متساويين |
| **notEquals** | بتنجح لما القيمتين مش متساويين |
| **gt / gte** | أكبر من / أكبر من أو يساوي |
| **lt / lte** | أقل من / أقل من أو يساوي |
| **contains** | بتنجح لما النص بيحتوي على القيمة |
| **startsWith / endsWith** | بتنجح لما النص بيبدأ أو بينتهي بالقيمة |
| **matches** | بتنجح لما النص بيطابق regex pattern |
| **isNull / isDefined** | بتتأكد لو القيمة null أو متعرّفة |
| **isNumber / isString / isBoolean / isArray** | بتتأكد من نوع البيانات |
| **isJson** | بتتأكد إن القيمة JSON صالح |
| **in / notIn** | بتتأكد لو القيمة ضمن قائمة معينة |
| **between** | بتتأكد لو الرقم بين قيمتين |
| **length** | بتتأكد من طول النص أو المصفوفة |
| **expect()** | function من مكتبة Chai - بتبدأ بيها الـ assertion |
| **test()** | function في Bruno بتعرّف اختبار جديد بعنوان ودالة |
| **Data-driven Testing** | تشغيل نفس الاختبار مرات كتير ببيانات مختلفة من ملف CSV أو JSON |
| **Test Suite** | مجموعة اختبارات مترابطة مع بعض |
| **Pass / Fail** | الاختبار نجح أو فشل |
| **Reporter** | أداة بتطلع نتائج الاختبارات في صيغة معينة (JSON, JUnit, HTML) |

---

## 📊 مصطلحات GraphQL

| المصطلح | الشرح |
|---------|-------|
| **GraphQL** | لغة استعلام للـ APIs - بتجيبلك الحقول اللي طلبتها بالظبط |
| **Query** | طلب قراءة بيانات في GraphQL (زي GET في REST) |
| **Mutation** | طلب تعديل بيانات في GraphQL (زي POST/PUT/DELETE في REST) |
| **Subscription** | اتصال مستمر بيبعتلك updates لما البيانات تتغير (real-time) |
| **Schema** | تعريف البيانات المتاحة في الـ GraphQL API - إيه الأنواع والحقول الموجودة |
| **Field** | حقل بيانات في الـ query. مثال: `name` في `{ user { name } }` |
| **Variable** | متغير بتمرره مع الـ query. مثال: `query GetUser($id: ID!) { user(id: $id) { name } }` |
| **Fragment** | قطعة قابلة لإعادة الاستخدام من الـ query |
| **Over-fetching** | مشكلة REST: الـ API بيرجعلك بيانات أكتر مما محتاج |
| **Under-fetching** | مشكلة REST: محتاج تعمل أكتر من request عشان تجمّع البيانات اللي عايزها |

---

## ⚙️ مصطلحات gRPC

| المصطلح | الشرح |
|---------|-------|
| **gRPC** (Google Remote Procedure Call) | بروتوكول اتصال سريع من Google - أسرع من REST عشان بيستخدم Protocol Buffers |
| **Protocol Buffers (Protobuf)** | صيغة بيانات ثنائية (binary) أسرع وأصغر من JSON |
| **Proto File** | ملف `.proto` بيعرّف الـ services والـ messages المتاحة |
| **Service** | مجموعة methods/functions متاحة في الـ gRPC server |
| **Unary Call** | طلب واحد → رد واحد (زي REST العادي) |
| **Server Streaming** | طلب واحد → الـ server بيرد بأكتر من رسالة |
| **Client Streaming** | العميل بيبعت أكتر من رسالة → رد واحد |
| **Bidirectional Streaming** | الاتنين بيبعتوا رسائل في نفس الوقت |
| **Server Reflection** | الـ server بيقول لـ Bruno إيه الـ services المتاحة من غير ما تحمّل proto file |
| **Message** | هيكل البيانات اللي بتتبعت أو بتترجع في gRPC |

---

## 🔌 مصطلحات WebSocket

| المصطلح | الشرح |
|---------|-------|
| **WebSocket** | بروتوكول اتصال ثنائي الاتجاه - الـ connection بتفضل مفتوحة مش زي HTTP |
| **ws://** | WebSocket connection بدون تشفير |
| **wss://** | WebSocket connection مشفر (زي الفرق بين HTTP و HTTPS) |
| **Handshake** | عملية فتح الاتصال - بيبدأ كـ HTTP request وبيتحول لـ WebSocket |
| **Frame** | وحدة البيانات في WebSocket - الرسالة بتتقسم لـ frames |
| **Subprotocol** | بروتوكول فرعي بيحدد شكل الرسائل المتبادلة |
| **Ping / Pong** | رسائل بتتبادل عشان تتأكد إن الاتصال لسه شغال |
| **Auto-reconnect** | إعادة الاتصال تلقائياً لما الـ connection تقع |

---

## 📨 مصطلحات SOAP

| المصطلح | الشرح |
|---------|-------|
| **SOAP** (Simple Object Access Protocol) | بروتوكول أقدم من REST بيستخدم XML. لسه موجود في البنوك والمؤسسات الحكومية |
| **WSDL** (Web Services Description Language) | ملف XML بيوصف الـ SOAP service - إيه العمليات المتاحة وإيه شكل البيانات |
| **SOAP Envelope** | الغلاف اللي بيلف الرسالة. بيتكون من Header (اختياري) و Body |
| **SOAP Body** | جسم الرسالة - فيه البيانات الفعلية |
| **SOAP Header** | معلومات إضافية زي authentication (اختياري) |
| **SOAP Action** | header بيحدد العملية اللي عايز تنفذها |
| **Namespace** | بيمنع تعارض الأسماء في XML |

---

## 🔀 مصطلحات Git والتعاون

| المصطلح | الشرح |
|---------|-------|
| **Git** | نظام version control بيتتبع التغييرات في الملفات |
| **Repository (Repo)** | مستودع الكود - فولدر فيه كل الملفات مع تاريخ التغييرات |
| **Clone** | نسخ repo كامل من الـ remote لجهازك |
| **Commit** | حفظ التغييرات مع رسالة بتوصف إيه اللي اتغير |
| **Push** | رفع الـ commits من جهازك للـ remote |
| **Pull** | سحب آخر التغييرات من الـ remote لجهازك |
| **Branch** | فرع مستقل من الكود - بتشتغل فيه بدون ما تأثر على الكود الأساسي |
| **Merge** | دمج التغييرات من branch لـ branch تاني |
| **Pull Request (PR)** | طلب مراجعة ودمج التغييرات بتاعتك |
| **Merge Conflict** | لما شخصين عدّلوا نفس السطر - محتاج تحل يدوياً |
| **Diff** | الفرق بين نسختين من الملف |
| **Remote** | الـ server اللي عليه الـ repo (GitHub, GitLab, Bitbucket) |
| **Git-friendly** | صيغة الملفات قابلة للقراءة والمقارنة في Git (نصية مش binary) |

---

## 🖥️ مصطلحات CLI و CI/CD

| المصطلح | الشرح |
|---------|-------|
| **CLI** (Command Line Interface) | واجهة سطر الأوامر - بتشغّل Bruno من الـ terminal |
| **bru** | أمر Bruno CLI. مثال: `bru run --env production` |
| **CI/CD** (Continuous Integration / Continuous Deployment) | أتمتة بناء واختبار ونشر الكود |
| **Pipeline** | سلسلة خطوات بتتنفذ أوتوماتيكياً (build → test → deploy) |
| **GitHub Actions** | خدمة CI/CD من GitHub - بتشغّل الـ pipeline تلقائياً |
| **Jenkins** | أداة CI/CD مفتوحة المصدر - بتثبتها على الـ server بتاعك |
| **JUnit** | صيغة تقارير اختبارات XML - معيار في CI/CD tools |
| **Reporter** | أداة بتطلع تقارير الاختبارات في صيغة معينة |
| **--env** | flag في CLI بيحدد الـ environment. مثال: `bru run --env staging` |
| **--reporter** | flag بيحدد نوع التقرير (json, junit, html) |
| **--sandbox** | flag بيحدد وضع الـ sandbox (safe, developer) |
| **--bail** | flag بيوقف التنفيذ عند أول فشل |

---

## 🔒 مصطلحات الأمان وإدارة الأسرار

| المصطلح | الشرح |
|---------|-------|
| **Secret** | أي بيانات حساسة (API keys, passwords, tokens) مش لازم تتحفظ في Git |
| **Secret Variable** | متغير في Bruno متعلّم عليه إنه سري - بيتقنّع في الواجهة |
| **Secret Masking** | إخفاء قيمة الـ secret في الواجهة والـ logs - بتظهر كـ `******` |
| **DotEnv (.env)** | ملف على جهازك فيه متغيرات حساسة. مش بيتعمله git commit |
| **HashiCorp Vault** | أداة enterprise لإدارة الأسرار - بتخزّن وتوزع secrets بشكل آمن |
| **AWS Secrets Manager** | خدمة Amazon لإدارة الأسرار في السحابة |
| **Azure Key Vault** | خدمة Microsoft لإدارة الأسرار والشهادات |
| **SCIM** (System for Cross-domain Identity Management) | بروتوكول لإدارة المستخدمين أوتوماتيكياً في المؤسسات |

---

## 📋 مصطلحات OpenAPI

| المصطلح | الشرح |
|---------|-------|
| **OpenAPI Specification (OAS)** | معيار لوصف REST APIs - ملف YAML أو JSON فيه كل تفاصيل الـ API |
| **Swagger** | الاسم القديم لـ OpenAPI. SmartBear بتملك الاسم والأدوات |
| **Swagger UI** | واجهة مرئية بتعرض الـ OpenAPI spec وبتسمح بتجربة الـ endpoints |
| **Spec** | اختصار لـ specification - الملف اللي بيوصف الـ API |
| **Import** | استيراد OpenAPI spec في Bruno وتحويله لـ collection |
| **Export** | تصدير الـ collection كـ OpenAPI spec |
| **Sync** | مزامنة - لما الـ spec يتغير الـ collection يتحدث أوتوماتيكياً |

---

## 💻 مصطلحات عامة في البرمجة

| المصطلح | الشرح |
|---------|-------|
| **Callback** | function بتتنفذ بعد ما حاجة تانية تخلص |
| **Promise** | كائن JavaScript بيمثل عملية هتخلص في المستقبل |
| **Async / Await** | طريقة لكتابة كود asynchronous بشكل أوضح من الـ callbacks |
| **Library** | مكتبة كود جاهزة تقدر تستخدمها في الـ scripts |
| **npm** (Node Package Manager) | مدير حزم Node.js - بتثبت منه الـ Bruno CLI |
| **JSON Schema** | تعريف هيكل وأنواع البيانات في JSON |
| **Regex** (Regular Expression) | نمط بيوصف شكل معين من النص - مفيد في الـ matching والـ validation |
| **Base64** | طريقة encoding بتحوّل البيانات لنص. بتتستخدم في Basic Auth والـ attachments |
| **Hash** | تحويل بيانات لقيمة ثابتة الطول (fingerprint). أشهرهم MD5 و SHA256 |
| **HMAC** | Hash-based Message Authentication Code - hash مع secret key |
| **Middleware** | كود بيشتغل في النص بين الـ request والـ response |
| **Mock** | بيانات وهمية بتحاكي الـ API الحقيقي عشان تختبر من غير ما تعتمد على الـ server |
| **Pagination** | تقسيم البيانات لصفحات. مثال: `?page=1&limit=20` |
| **Rate Limit** | حد أقصى لعدد الطلبات في فترة زمنية |
| **Webhook** | الـ server بيبعتلك notification لما حاجة تحصل (عكس الـ polling) |
| **Polling** | إنك تسأل الـ server كل شوية: فيه حاجة جديدة؟ |
| **Idempotent** | العملية نتيجتها واحدة مهما كررتها. GET و PUT و DELETE عمليات idempotent |

---

← [الصفحة الرئيسية](../README.md)

</div>
