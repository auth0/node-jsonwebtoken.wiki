With version 9 we had a couple of breaking changes.

### [fix(sign&verify)!: Remove default none support from sign and verify methods, and require it to be explicitly configured](https://github.com/auth0/node-jsonwebtoken/pull/851)

This PR removes default support for `none` on the verify method, in order to use the `none` algorithm you will need to explicitly configure `none`.

#### Verifying

Prior to v9 we would default to then `none` algorithm if an unsigned token was being verified, now we require it to configured in the algorithms option.

```javascript
const unsigned = jwt.sign({ foo: 'bar' }, 'secret', { algorithm: 'none' });
const decoded = jwt.verify(unsigned, undefined, { algorithms: ['none'] });
```

#### Signing

Nothing has changed with the API signing, but just to be aware you will need to specify the `none` algorithm when wanting to create unsigned tokens.

```javascript
const sign_none = jwt.sign({ foo: 'bar' }, undefined, { algorithm: 'none' });
```


### [fix!: Prevent accidental use of insecure key sizes & misconfiguration of secrets](https://github.com/auth0/node-jsonwebtoken/pull/852)

If you are signing using a public key which has a modulus length of less than `2048` you will need set `allowInsecureKeySizes` to `true` in the options.

```javascript
jwt.sign({ foo: 'bar' }, privateKey, { algorithm: 'RS256', allowInsecureKeySizes: true })
```


