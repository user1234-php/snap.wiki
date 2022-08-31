# KICHAIN-2 MAINNET STATE-SYNC SNAPSHOT

PEERS="df7cb8245b5bc33286fef89ce32857079d73175b@167.235.51.156:26656"
SNAP_RPC="http://167.235.51.156:26657"




LATEST_HEIGHT=$(curl -s $SNAP_RPC/block | jq -r .result.block.header.height) &&
BLOCK_HEIGHT=$((LATEST_HEIGHT - 1000)) &&
TRUST_HASH=$(curl -s "$SNAP_RPC/block?height=$BLOCK_HEIGHT" | jq -r .result.block_id.hash)

# check
echo $LATEST_HEIGHT $BLOCK_HEIGHT $TRUST_HASH

# if OUTPUT ok! - do next

sudo systemctl stop kichaind && kid tendermint unsafe-reset-all

# download addrbook
wget -O $HOME/.kid/config/addrbook.json "https://github.com/user1234-php/kichain/raw/main/addrbook.json"

sed -i.bak -e "s/^persistent_peers *=.*/persistent_peers = \"$PEERS\"/" $HOME/.kid/config/config.toml

sed -i.bak -E "s|^(enable[[:space:]]+=[[:space:]]+).*$|\1true| ; \
s|^(rpc_servers[[:space:]]+=[[:space:]]+).*$|\1\"$SNAP_RPC,$SNAP_RPC\"| ; \
s|^(trust_height[[:space:]]+=[[:space:]]+).*$|\1$BLOCK_HEIGHT| ; \
s|^(trust_hash[[:space:]]+=[[:space:]]+).*$|\1\"$TRUST_HASH\"| ; \
s|^(seeds[[:space:]]+=[[:space:]]+).*$|\1\"\"|" $HOME/.kid/config/config.toml

sudo systemctl restart kichaind
journalctl -u kichaind -f -o cat | grep snapshot
