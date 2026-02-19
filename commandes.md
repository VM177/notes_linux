# Notes commandes linux

## Installaton tar.gz
Dans le dossier qui porte le tar.gz 
```
tar -xzf postman-linux-x64.tar.gz                              //extrait le tar.gz
sudo mv Postman /opt/                                          //deplace dans opt
sudo ln -s /opt/Postman/Postman /usr/bin/postman               //cree un lien symbolique
```
## Requete API
### Test Etat API
- Pour tester une api :
```
curl -v https://mon-api-domain.com/endpoint \
  -H "Token MY_TOKEN"
```
ex :
```
curl -v https://atlasea-dbdev.sb-roscoff.fr/tracker \
  -H "Token azertyuiop"
```

- Pour tester le SSL du serveur qui distribue l'API
```
openssl s_client -connect mon-api-domain.com:443
```
ex :
```
openssl s_client -connect atlasea-dbdev.sb-roscoff.fr:443
```
