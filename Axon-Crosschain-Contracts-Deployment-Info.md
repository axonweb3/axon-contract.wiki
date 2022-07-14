## Testnet

```
// 用户发起跨链请求时将自己的跨链资产锁定在跨链 Cell 中，其 Lock 为 crosschain-lock，
// 而 Type 为 sUDT （根据实际跨链情况可有可无）
crosschain-lock = {
    tx_hash = "0x36f0b733b056fce35477622a818c930b35c7772ab80cf599e30575635c8fac04",
    code_hash = "0x33823dfb574bbfe453dde89eda4832c49abfb649be639c3c629c0657c7da77fb",
    type_id = "0xed777d7be644d5aba15902acb84616f79b9445992e0c2e1c017a075157c71587"
}

// it's empty check, just for test
crosschain-lock = {
    tx_hash = "0x65bb542bab44a1769379cca21c70e031d753942b272f7b6ac1b87e95d4325d24",
    code_hash = "0x97e6179be134d47ca10322a1534d8dcb65052de7e099b5556bea924137839bab",
    type_id = "0xe6716305da395dbd3dc094695b2a6dc9160e186e41102cceac377d78a350c962"
}
```

```
// 用户发起跨链请求时需要附带的 Type，该 Type 放入单独的 Cell 中，该 Cell 的 Lock 为普通的 Secp256k1
crosschain-request = {
    tx_hash = "0x272168c3d7c4576398f6cb82a15490ad07b11602c0af8810f7dc0fd4252717fb",
    code_hash = "0xb14817a81bea1231a787122943a487884b193bcf90db94a7afe9ef1ac8c5deb5",
    type_id = "0x34273305d827fff6272418602530560051d547c40c907f61c290de620a27a2ca"
}
```

```
// 该 Lock 为存储 Axon 的跨链信息，目前为由单个角色通过 Secp256k1 来解锁和更新信息，
// 后期将升级为由多个角色通过 BLST 来解锁和更新信息
crosschain-metadata = {
    tx_hash = "0xbb08fe0727449919a5d9f7d8d3333d57d56730dcab9ccfd1ba6ca47c7c0ae9bf",
    code_hash = "0x4f0eac26544fe1ed861711ba7cb9379c47b792c08a7ed1e22875e4d5a2a0fdc2",
    type_id = "0x58880d8e3b9ce21af9bcc0d60552db84436a19fbacb3550e1c6684ac42bccd29"
}
```