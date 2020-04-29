# Sample code
### create the wallet
```
class Wallet {
  Uint8List _privKey;
  Uint8List _pubKey;

  Wallet.fromPrivateKey(Uint8List key) {
    this._privKey = key;
    this._pubKey = privateKeyToPublicKey(key);
  }

  String getAddressString() {
    return bufferToHex(publicKeyToAddress(_pubKey));
  }

  Uint8List getPrivateKey() {
    return this._privKey;
  }
}
```

### create hash
```
Uint8List keccak(dynamic a, {int bits: 256}) {
  a = bytes.toBuffer(a);
  Digest sha3 = new Digest("SHA-3/${bits}");
  return sha3.process(a);
}

Uint8List keccak256(dynamic a) {
  return keccak(a);
}

Uint8List sha256(dynamic a) {
  a = bytes.toBuffer(a);
  Digest sha256 = new Digest("SHA-256");
  return sha256.process(a);
}

Uint8List ripemd160(dynamic a, {bool padded: false}) {
  a = bytes.toBuffer(a);
  Digest rmd160 = new Digest('RIPEMD-160');
  var hash = rmd160.process(a);
  if (padded) {
    return bytes.setLength(hash, 32);
  } else {
    return hash;
  }
}

Uint8List rlphash(dynamic a) {
  a = bytes.toBuffer(a);
  return keccak(Rlp.encode(a));
}
```