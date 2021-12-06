### 1. Deploy near-dns smart contract

npm run dev:deploy:contract

`> near-dns@0.1.0 dev:deploy:contract`
`> near dev-deploy`

`Starting deployment. Account id: dev-1636400061147-63712306513878, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: ./out/main.wasm`
`Transaction Id 5kSXnG53rjBBDUb5LUJeKf5HnZWvHfk5q7xdGXHomJtS`
`To see the transaction in the transaction explorer, please open this url in your browser`
`https://explorer.testnet.near.org/transactions/5kSXnG53rjBBDUb5LUJeKf5HnZWvHfk5q7xdGXHomJtS`
`Done deploying to dev-1636400061147-63712306513878`

### 2. Update coredns-near config file “Corefile” :

`# NEAR DNS smart contract. `
`neardns dev-1636400061147-63712306513878`

### 3. Build coredns

`./build-standalone.sh`

### 4. Run coredns

`./coredns -dns.port 1053 `

### 5. Update near-link .env file

`NEAR_LINK_NAME_SERVER = <coredns_instance_ip>:1053`
`NEAR_LINK_PORT = 3000`

### 6. Run near-link

`npm run start`

