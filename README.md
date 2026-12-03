# Flop-Testnet

<img width="1475" height="571" alt="image" src="https://github.com/user-attachments/assets/626a0be2-5e17-4640-8842-d441464674ed" />

:globe_with_meridians: Public RPC:  https://flop-test.corenodehq.xyz wss://flop-test.corenodehq.xyz

```
mkdir -p ~/flop-rpc && cd ~/flop-rpc
curl -fSLO "https://github.com/flop-labs/network/releases/download/testnet%2Fv0.1.0-early.1/flop_testnet-918abd58fb16306b.raw.json"
curl -fSLO "https://github.com/flop-labs/network/releases/download/testnet%2Fv0.1.0-early.1/flop_testnet-918abd58fb16306b.raw.json.sha256"
sha256sum -c flop_testnet-918abd58fb16306b.raw.json.sha256
```
```
IMAGE="ghcr.io/flop-labs/flop-core/node-testnet:v0.1.577@sha256:b0cbb62887d9db5f2b0532ff1be593ed89c4b4acfa863a2d403ff7e013c8dd71"

docker stop flop-testnet-observer && docker rm flop-testnet-observer
docker run -d --name flop-testnet-observer \
  --restart unless-stopped \
  --entrypoint zkv-relay \
  -v flop-testnet-data:/data \
  -v "/root/flop-rpc/flop_testnet-918abd58fb16306b.raw.json:/spec/chain.raw.json:ro" \
  -p 127.0.0.1:9944:9944 \
  -p 0.0.0.0:30333:30333 \
  "$IMAGE" \
  --chain /spec/chain.raw.json \
  --base-path /data \
  --listen-addr /ip4/0.0.0.0/tcp/30333 \
  --public-addr "/ip4/$(wget -qO- eth0.me)/tcp/30333" \
  --rpc-port 9944 \
  --rpc-external \
  --rpc-cors all \
  --rpc-methods safe \
  --rpc-max-connections 256 \
  --rpc-message-buffer-capacity-per-connection 1024 \
  --no-prometheus \
  --no-telemetry \
  --no-mdns \
  --state-pruning archive \
  --blocks-pruning archive
```
```
rpc() {
  curl -s -H 'content-type: application/json' \
    -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":${2:-[]}}" \
    http://127.0.0.1:9944 | jq -r .result
}

rpc chain_getBlockHash '[0]'
rpc system_health
rpc system_localPeerId
```
```
docker logs -f flop-testnet-observer
```
<img width="654" height="244" alt="image" src="https://github.com/user-attachments/assets/4b57cd54-69fc-4017-bd4e-72dd6ba368c6" />

<img width="1545" height="334" alt="image" src="https://github.com/user-attachments/assets/b75599c2-5974-4037-8864-6d039dcf11fa" />

```
rpc() { curl -s -H 'content-type: application/json' -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":${2:-[]}}" http://127.0.0.1:9944 | jq -r .result; }
ref() { curl -s -H 'content-type: application/json' -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":${2:-[]}}" https://testnet.flop.network | jq -r .result; }

IP=$(wget -qO- eth0.me)
PEER1=$(rpc system_localPeerId)
HEALTH1=$(rpc system_health | jq -c .)
FIN_HASH1=$(rpc chain_getFinalizedHead)
HEIGHT1=$(( $(rpc chain_getHeader "[\"$FIN_HASH1\"]" | jq -r .number) ))
CHECK_H1=$((HEIGHT1 - 5))
LOCAL_H1=$(rpc chain_getBlockHash "[$CHECK_H1]")
REF_H1=$(ref chain_getBlockHash "[$CHECK_H1]")
UTC1=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

echo "=== OBSERVATION 1 ==="
echo "Advertised public P2P multiaddress / Peer ID: /ip4/$IP/tcp/30333/p2p/$PEER1"
echo "Observation 1: UTC=$UTC1 | LocalFinalized=$HEIGHT1 | Height=$CHECK_H1 | LocalHash=$LOCAL_H1 | RefHash=$REF_H1 | Health=$HEALTH1"

docker restart flop-testnet-observer >/dev/null
sleep 15

PEER2=$(rpc system_localPeerId)
HEALTH2=$(rpc system_health | jq -c .)
FIN_HASH2=$(rpc chain_getFinalizedHead)
HEIGHT2=$(( $(rpc chain_getHeader "[\"$FIN_HASH2\"]" | jq -r .number) ))
CHECK_H2=$((HEIGHT2 - 5))
LOCAL_H2=$(rpc chain_getBlockHash "[$CHECK_H2]")
REF_H2=$(ref chain_getBlockHash "[$CHECK_H2]")
UTC2=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

echo "=== OBSERVATION 2 & RESTART ==="
echo "Observation 2: UTC=$UTC2 | LocalFinalized=$HEIGHT2 | Height=$CHECK_H2 | LocalHash=$LOCAL_H2 | RefHash=$REF_H2 | Health=$HEALTH2"
echo "Peer ID After Restart: $PEER2"
```
