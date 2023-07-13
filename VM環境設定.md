# 安裝nodejs
```
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

sudo npm install pm2 -g
sudo apt install git
```

# 建立新使用者
```
sudo useradd -G root -m webuser
```

# 安裝pm2-logrotate
```
pm2 install pm2-logrotate
```

# 設定git remote
```
git add remote origin https:...git
git fetch
git pull origin main
```

