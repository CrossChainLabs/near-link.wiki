### 1. Deploy near-dns smart contract
```
npm run dev:deploy:contract
```

```
near dev-deploy
...
Done deploying to dev-1636400061147-63712306513878
```

### 2. Update coredns-near config file “Corefile” :

```
# NEAR DNS smart contract.
neardns dev-1636400061147-63712306513878
```

### 3. Build coredns

```
./build-standalone.sh
```

### 4. Run coredns

```
./coredns -dns.port 1053
```

### 5. Update near-link .env file

```
NEAR_LINK_NAME_SERVER = <coredns_instance_ip>:1053
NEAR_LINK_PORT = 3000
```

### 6. Run near-link

```
npm run start
```

