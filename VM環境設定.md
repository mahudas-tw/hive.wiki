# 安裝nodejs
```
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

sudo npm install pm2 -g
sudo apt install git
```

# 切換到共用帳號
為了讓不同的夥伴連線進去後能access同樣的pm2(pm2是認帳號的)，所以不同的人連線進入後需要切換到一個共用帳號。  
可以建立新的使用者或是直接切換成`root`操作:

## 建立新使用者
```
sudo useradd -G root -m webuser
```

## 切換使用者
```
sudo su root // 或是webuser
```

# 安裝pm2-logrotate
```
pm2 install pm2-logrotate
```

# web檔案放置路徑
請放置在 `/var/www` 目錄之下，如果沒有該目錄，請以「共同帳號」的身份建立(或是建立後給予存取權)

# 設定git remote
```
git remote add origin https://帳號:token@github.com/...git
git fetch
git pull origin main
```

GitHub的帳號與token盡量不要用個人的，請用公用的。  
公用的帳號與token須設定時跟主管索取。
