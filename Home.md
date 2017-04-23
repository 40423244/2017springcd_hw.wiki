# GitHub推送指令

<pre>git clone 倉儲網址

cd 資料夾名稱

git add -A

git commit -m"推送說明"

git push origin gh-pages

帳號

密碼</pre>

# Fossil推送指令

<pre>mkdir bg8

cd bg8

fossil clone https://mde2a2.kmol.info/cdbg8 bg8.fossil

fossil open ./bg8.fossil

fossil add .

fossil remote-url off

fossil commit -m "推送說明"

fossil push https://帳號@mde2a2.kmol.info/cdbg8

密碼</pre>
