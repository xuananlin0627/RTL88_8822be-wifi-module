# RTL88_8822be-wifi-module
Activate RTL88_8822be-wifi-module

先確認是否讀到wifi模組     
lspci -knn | grep Net -A3        
應顯示
Kernel modules : rtw88_8822be      
上述情況代表有讀取但還沒有韌體驅動

網站下載韌體
https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/rtw88/rtw8822b_fw.bin

下載完成後放入 /lib/firmware/rtw88 資料夾底下      
若沒有請先建資料夾
sudo mkdir /lib/firmware/rtw88

複製檔案        
sudo cp /上述的檔案存在的路徑 /lib/firmware/rtw88

接著執行      
sudo modprobe -r rtw88_8822be        
sudo modprobe rtw88_8822be

重新執行       
lspci -knn | grep Net -A3

應顯示      
Kernel driver in use : rtw_8822be      
Kernel modules : rtw88_8822be        
表示驅動成功安裝
並且系統選單應出現wifi圖示

執行      
ip link show       
確認是否有wlan0或是wlp1s0，有則成功啟用
