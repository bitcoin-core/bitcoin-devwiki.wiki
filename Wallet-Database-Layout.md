The wallet database is a SQLite Database.

# Pragmas

The database has several pragmas set on it

- `locking_mode = exclusive`
- `fullfsync = true`
- `application_id = <network magic>`
- `user_version = 0`

- `synchronous = off` if `-unsafesqlitesync`

# Tables

- `CREATE TABLE main(key BLOB PRIMARY KEY NOT NULL, value BLOB NOT NULL)`

## `main`

| `key` | `value | Description |
|-------|--------|-------------|
| `0x07 "acentry"` | | No longer used
| `0x11 "activeexternalspk" <uint8 output type>` | `<uint256 id>` | Descriptor ID for the SPKM active for an output type for receiving addresses. |
| `0x11 "activeinternalspk"` <uint8 output type> ` | `<uint256 id>` | Descriptor ID for the SPKM active for an output type for change addresses. |
| `0x12 "bestblock_nomerkle"` | `<CBlockLocator locator>` | Locator for the block that the wallet is synced up to |
| `0x09 "bestblock"` | `<CBlockLocator locator>` | Usually an empty locator, field used by old wallets that stored the best block when the wallet stored merkle branches |
| `0x04 "ckey" <pubkey length> <pubkey>` | `<encrypted key length> <encrypted key> <uint256 checksum>` | Legacy wallet encrypted private keys |
| `0x07 "cscript" <uint160 script id>` | `<script length> <script>` | Legacy wallet redeem or witness script |
| `0x0a "defaultkey"` | `<pubkey len> <pubkey>` | A public key |
| `0x08 "destdata" <address len> <address> 0x04 "used"`| `"1"` or `"p"`| Whether an address has been used before.
| `0x08 "destdata" <address len> <address> <length> "rr" <n>` | `<some string>` | Receive request for an address |
| `0x05 "flags"` | `<uint64 flags>` | Wallet feature flags |
| `0x07 "hdchain"` | `<CHDChain hdchain>` | Legacy wallet HD chain information |
| `0x07 "keymeta"` |
| `0x03 "key"` |
| `0x0a "lockedutxo"` |
| `0x04 "mkey"` |
| `0x10 "minversion"` |
| `0x04 "name"` |
| `0x04 "wkey"` |
| `0x0c "orderposnext"` |
| `0x04 "pool"` |
| `0x07 "purpose"` |
| `0x08 "settings"` |
| `0x02 "tx" <uint256 txid>` | `<CTransaction tx> <uint256 block hash> 0x00 <int32 state index> 0x00 <map size> (<One of "n", "timesmart", "from", "message", "comment", "to", "replaces_txid", or "replaced_by_txid"> <string value>)* <vector len> (<One of "Message" or "PaymentRequest"> <string value>)* 0x00000000 <uint32 time received> 0x00 0x00` | A transaction in the wallet with metadata 
| `0x0a "wtxvariant"` |
| `0x07 "version"` |
| `0x10 "walletdescriptor"` |
| `0x15 "walletdescriptorcache"` |
| `0x17 "walletdescriptorlhcache"` |
| `0x14 "walletdescriptorckey"` |
| `0x13 "walletdescriptorkey"` |
| `0x09 "watchmeta"` |
| `0x06 "watchs"` |
