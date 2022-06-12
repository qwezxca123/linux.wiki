# $
![image](https://user-images.githubusercontent.com/79677968/173026256-92138537-89be-4bd1-9b73-a3d289feae6c.png)
<pre>
補充
'!!' 會輸出上個指令
'$$' 輸出當前shell的PID
'$_' 輸出最後一個參數(指令的最末參數或執行指令後的輸出)
</pre>
# tar
<pre>
參數:
-c 打包
-x 解壓縮
-t 檢視壓縮檔內容
-z 用gzip壓縮
-v 輸出被處理檔案
-P 使用絕對路徑
-f 後面要指定壓縮檔名稱，參數要放最後或者跟其他參數分開寫
</pre>
![image](https://user-images.githubusercontent.com/79677968/173031603-9b3a512a-e313-4968-a37d-ec0b06d126ba.png)
![image](https://user-images.githubusercontent.com/79677968/173031635-ecfb3bf9-4765-4050-8164-e9249e156b40.png)
# mount
<pre>
mount 查詢掛載裝置和位置
mount -t 格式 設備路徑 掛載路徑
umount 欲卸載路徑
</pre>
# find
<pre>
find 目錄 參數
參數:
-name  檔案名稱
-type  檔案類型(d目錄,f一般檔案)
-perm  檔案權限
-empty 找空檔案
-exec  對結果執行指令
-user  檔案擁有者
-size  檔案大小
(例:find . -size +50M -size -100M 找出檔案大小為50~100M的檔案)
-mtime 最後修改時間(天)
-mmin  最後修改時間(分)
-atime 最後存取時間(天)
-amin  最後存取時間(分)
-ctime 檔案資訊修改時間(天)
-cmin  檔案資訊修改時間(分)
(例:find . -mtime +3 -mtime -10 找修改時間在3~10天前的檔案)
參數前加'!'為排除
</pre>
# 權限
<pre>
ls -l 查看目錄內容權限
r 可讀取，如:使用ls列出目錄內容或讀取檔案內容
w 可更動，如:寫入、刪除、建立、更名
x 可執行，進入目錄以及執行檔案
</pre>
![image](https://user-images.githubusercontent.com/79677968/173041118-4e7a36d4-96d8-447a-b975-9a6d60e11a13.png)
<pre>
令權限依序為0123456789
0表類型，資料夾為d，檔案為-
123表擁有者權限
456表群組成員權限
789表其他使用者權限
</pre>
# && || ;
<pre>
a && b a成功，執行b
a || b a失敗，執行b
a ; b  執行a，執行b
</pre>
![image](https://user-images.githubusercontent.com/79677968/173043237-2bd42bb7-d927-440d-a08e-dad9746dc13e.png)
# 行程狀態
![image](https://user-images.githubusercontent.com/79677968/173044943-bbcac4af-63d3-4a69-be5b-da8baa020e59.png)
<pre>
USER    擁有者
PID     編號
%CPU    CPU使用率
%MEM    記憶體使用率
VSZ     虛擬記憶體使用量(KB)
RSS     固定占用記憶體(KB)
TTY     終端產生編號
STAT    狀態(S睡眠，R執行)
START   啟動日期
TIME    實際使用CPU的時間
COMMAND 指令
</pre>
<pre> pstree 列出關聯列表(樹狀圖)</pre>
# &背景執行
<pre>
指令最後加上&，即背景執行

jobs 查詢背景工作

fg ( %編號 / PID) 將工作放到前景

bg ( %編號 / PID) 使工作繼續執行

kill ( %編號 / PID) 刪除工作

ctrl + z 將工作暫停放到背景

補充:
kill -l 可看到不同的方法參數
</pre>
# 指令優先
<pre>
nice -n 數字 指令
renice -n 數字 PID 更新nice值
數字在-20 ~ 19間，越小越優先，預設為0

另外PRI為linux系統定義的優先權序，預設80，小的優先
</pre>
![image](https://user-images.githubusercontent.com/79677968/173183137-c67ec205-a3eb-4876-aa65-213868afb8c0.png)
# 內、外部命令
## 內部命令(內建在shell的指令)
![image](https://user-images.githubusercontent.com/79677968/173193275-7be34ad6-944b-4304-ac94-7c62f048175d.png)
## 外部命令(額外的執行檔或指令稿)
![image](https://user-images.githubusercontent.com/79677968/173193337-a4e81f25-5042-496b-abdd-72c7055c4803.png)
<pre>外部命令會另外產生行程，效率較低</pre>
# ()
![image](https://user-images.githubusercontent.com/79677968/173193247-f4fa392e-b916-40c9-a20e-58750db8e461.png)
<pre>()會產生子程序，子程序本不影響母層級</pre>
# ${}
![image](https://user-images.githubusercontent.com/79677968/173193932-4573fbd3-a181-487b-ac35-7de170a65f3a.png)
<pre>
原為${}，{}可省略。
</pre>
# 殭屍行程
<pre>
子程序結束後的產物，一般會馬上被回收佔用資源
</pre>
# 孤兒行程
<pre>
母程序比子程序早結束行成孤兒程序
將會被第一支程序接管
</pre>
# su -
<pre>仿照使用者登入，進入一個完整的shell環境(環境變數改變)</pre>
![image](https://user-images.githubusercontent.com/79677968/173215157-20168cdc-8ebc-4d6b-9d8f-7c1e4295a0ba.png)
# 環境變量
<pre>
env         通常用來顯示系統環境變量
set | more  更多環境變量
</pre>
# 防火牆
<pre>
systemctl status firewalld  查看防火牆狀態
systemctl stop firewalld    停用防火牆
systemctl start firewalld   開啟防火牆
systemctl disable firewalld 關閉自動開啟防火牆
</pre>
firewalld 的區域（zone）可用來設定網路連線、介面等所處的運作環境，對內使用的區域其防火牆規則會較為寬鬆，反之若是對外的區域其規則會較為嚴謹。
<br><br>
一條網路連線或介面只能隸屬於一個區域，我們可以自訂區域的設定，也可以直接從 firewalld 預設的幾個區域中選擇：
![image](https://user-images.githubusercontent.com/79677968/173216905-a421968d-6009-4b9f-ac04-0e3a8b4ccee5.png)
<br>from https://blog.gtwang.org/linux/centos-7-firewalld-command-setup-tutorial/
<pre>
firewall-cmd --get-zones                           列出已定義好的區域
firewall-cmd --list-all-zones                      列出所有區域及詳細內容
firewall-cmd --set-default-zone=區域               改變預設區域
firewall-cmd --get-services                        取得目前所有服務
firewall-cmd --zone=區域 --add-service=服務         在區域上添加服務
firewall-cmd --zone=區域 --remove-service=服務      在區域上刪除服務
                        ↑
(都是暫時設定，設定指令前加上--permanent才會永久保存)
firewall-cmd --zone=區域 --add-port=埠號/tcp        設定連接埠
firewall-cmd --reload                              重新載入設定(reload不用斷線，restart會斷線)
</pre>
[服務與白名單設定](https://blog.gtwang.org/linux/centos-7-firewalld-command-setup-tutorial/2/)