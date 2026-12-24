


##### https://auth.cern.ch/auth/realms/cern/protocol/openid-connect/auth?client_id=application-portal&redirect_uri=https%3A%2F%2Fapplication-portal.web.cern.ch%2F&state=7aebecd2-57da-41b3-90c6-0575c8c29e06&response_mode=fragment&response_type=id_token%20token&scope=openid&nonce=6fdadf85-7dbf-413d-81d5-fab0d10505e8&code_challenge=zB4FGwkIdDz4BNY9lyFvX18ab0n2N68jZ6E9zNCXxE4&code_challenge_method=S256


diff --git a/fbb.txt b/fbb.txt
new file mode 100644
index 0000000..f4ecdbe
--- /dev/null
+++ b/fbb.txt
@@ -0,0 +1 @@
+adding a new feature

## Hi there 👋

<!--

**Here are some ideas to get you started:**

🙋‍♀️ A short introduction - what is your organization all about?
🌈 Contribution guidelines - how can the community get involved?
👩‍💻 Useful resources - where can the community find your docs? Is there anything else the community should know?
🍿 Fun facts - what does your team eat for breakfast?
🧙 Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
-->

@Edgarruiz8585


### {traducir=traslado}

diff --git a/_posts/2022-02-01-newsletter.md b/_posts/2022-02-01-newsletter.md
new file mode 100644
index 0000000..ee4d308
--- /dev/null
+++ b/_posts/2022-02-01-newsletter.md
@@ -0,0 +1,24 @@
+---
+title: Samsung Internet Newsletter February 2022
+---
+
+This past month we have been....
+
+<!--more-->
+

```
curl -fsO "https://nodejs.org/dist/${VERSION}/SHASUMS256.txt.asc" \
&& gpgv --keyring="/path/to/nodejs-keyring.kbx" --output SHASUMS256.txt < SHASUMS256.txt.asc \
&& shasum --check SHASUMS256.txt
+Enjoy this month's highlights
```
:
+
+## [Samsung Internet | Samsung Developers](https://developer.samsung.com/internet)
+
+Insert your descriptive text here...
+* Why is this exciting or relevant?
+* You can use markdown
+
+— Your name: Edgar Manuel Ruiz Arias 
+ -apodo: Edgarruiz8585 
+<figure><img src="https://d3unf4s5rp9dfh.cloudfront.net/SDP/SNS_1280x630.jpg" alt="">
+<figcaption>Demos, articles and documentation to help you make the most of the latest web features in Samsung Internet.</figcaption>
+</figure>
+-https://paypal.me/edgarin8524jj?locale.x=es_XC&country.x=MX
+-https://www.samsung.com/mx/
+<!-- paste posts here -->
diff --git a/assets/css/style.scss b/assets/css/style.scss
index cb83d4d..0ff37fd 100644
--- a/assets/css/style.scss
+++ b/assets/css/style.scss
@@ -7,3 +7,10 @@ figure>img {
 	max-height: 30vh;
 	width: auto;
 }
+
+iframe[seamless]{
+    background-color: transparent;
+    border: 0px none transparent;
+    padding: 0px;
+    overflow: hidden;
+}
diff --git a/index.md b/index.md
index 0fd6bd9..d0bc01d 100644
--- a/index.md
+++ b/index.md
@@ -2,10 +2,9 @@
 title: Samsung Internet Newsletter Archive
 ---
 
-There has been {{site.posts.size}} newsletters made. 
-{% for post in site.posts %}
+<iframe frameborder="0" allowtransparency="true" scrolling="no" seamless="seamless" style="width:100%;" src="https://samsung.us11.list-manage.com/subscribe?u=498f4566539b5e6a3e0505d7d&id=d4fc769788"></iframe>
 
-## [{{ post.title }}]({{ post.url | relative_url }})
+There has been {{site.posts.size}} newsletters made. 
+{% for post in site.posts %}## [{{ post.title }}]({{ post.url | relative_url }})
 {{ post.excerpt }}
-
 {% endfor %}
