Use apt to install npm and node

```bash
sudo apt-get install nodejs npm
```
Install the tool 'n'
```bash
sudo npm i -g n
```
Use 'n' to upgrade Node to (eg) 22.18.0
```bash
sudo n 22.18.0
```

Use npm to upgrade to (eg) 10.9.3
```bash
sudo npm i -g npm@10.9.3
```

For versions of Arches below 7.6, you'll also need to install a particular version of Yarn
```bash
sudo npm i -g yarn@1.22.19
```


## Known working versions

| Arches version | node | npm | yarn |
|----------------|------|-----|------|
| 7.4    | 14.17.6 | 9.6.0 | 1.22.19 |
| 7.6            | 22.18.0 | 10.9.3 | |
| 8.0            | 22.18.0 | 10.9.3 | |

