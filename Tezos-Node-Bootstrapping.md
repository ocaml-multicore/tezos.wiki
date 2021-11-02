### Import a snapshot

```
rm -rf ~/.tezos-node
./tezos-node identity generate
./tezos-node config init --network granadanet # Test network
wget https://granadanet.xtz-shots.io/tezos-granadanet-641260.full # download snapshot
./tezos-node snapshot import ~/ocaml/snapshot/tezos-granadanet-641260.full
```

### Bootstrap - Normal mode

```
./tezos-node run --history-mode full --rpc-addr 127.0.0.1:8732 --connections 10
```

On another terminal

```
./tezos-client bootstrapped
```

Once this shows Node is Bootstrapped, it means the bootstrapping process is over.

### Bootstrap - Single process

```
./tezos-node run --history-mode full --rpc-addr 127.0.0.1:8732 --connections 10 --singleprocess
```

### Reconstruct

```
./tezos-node reconstruct
```