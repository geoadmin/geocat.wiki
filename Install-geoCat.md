##Clone
```
git clone --recursive https://github.com/camptocamp/geocat.git
cd geocat
```
##Création de la base de données.

Par défaut, `geocat2_trunk` avec owner `www-data`.

##Run
```
cd config
cp config_fgravin.sh config_{yourlogin}.sh
./startup.sh
```

##Populate
### Home
Go to [http://localhost:8182/geocat](http://localhost:8182/geocat)
### Admin
- Go to [Admin console](http://localhost:8182/geocat/srv/fre/admin.console)
- login `admin/admin`
- Import `iso19139.ch` schemas templates and samples