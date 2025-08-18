pocketbase hook에서는 btoa 또는 atob와 같은 base64 변환 함수를 사용 할 수 없습니다.

아래 코드를 pb_hooks/utils/base64.js로 저장하고 코드에서 `require()`로 import 후 사용 할 수 있습니다.

```javascript
const b64 = require(`${__hooks}/utils/base64.js`);
b64.encode("hello");  // 'aGVsbG8='
```

## `base64.js`

```javascript
/* ============================================================================
 * Base64 & Base64URL utilities (CommonJS for PocketBase JS hooks)
 * - encode / decode : standard Base64 (UTF-8 safe)
 * - encodeURLSafe / decodeURLSafe : URL-safe Base64 (RFC 4648 §5, no padding)
 * ========================================================================== */

const _CHARS = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
const _PAD = "=";

const _stripWhitespace = (s) => s.replace(/[\t\n\f\r ]+/g, "");
const _padBase64 = (s) => {
  const mod = s.length % 4;
  return mod ? s + "====".slice(mod) : s;
};

/* ASCII-only Base64 encode */
const _base64EncodeASCII = (str) => {
  let out = "", i = 0, len = str.length, c1, c2, c3;
  while (i < len) {
    c1 = str.charCodeAt(i++) & 0xff;
    if (i === len) {
      out += _CHARS.charAt(c1 >> 2);
      out += _CHARS.charAt((c1 & 0x3) << 4);
      out += "==";
      break;
    }
    c2 = str.charCodeAt(i++);
    if (i === len) {
      out += _CHARS.charAt(c1 >> 2);
      out += _CHARS.charAt(((c1 & 0x3) << 4) | ((c2 & 0xf0) >> 4));
      out += _CHARS.charAt((c2 & 0x0f) << 2);
      out += "=";
      break;
    }
    c3 = str.charCodeAt(i++);
    out += _CHARS.charAt(c1 >> 2);
    out += _CHARS.charAt(((c1 & 0x3) << 4) | ((c2 & 0xf0) >> 4));
    out += _CHARS.charAt(((c2 & 0x0f) << 2) | ((c3 & 0xc0) >> 6));
    out += _CHARS.charAt(c3 & 0x3f);
  }
  return out;
};

/* ASCII-only Base64 decode */
const _base64DecodeASCII = (b64) => {
  let s = _stripWhitespace(b64);
  s = _padBase64(s);
  let out = "", i = 0, len = s.length, c1, c2, c3, c4, n;
  while (i < len) {
    c1 = s.charAt(i++) === _PAD ? 64 : _CHARS.indexOf(s.charAt(i - 1));
    c2 = s.charAt(i++) === _PAD ? 64 : _CHARS.indexOf(s.charAt(i - 1));
    c3 = s.charAt(i++) === _PAD ? 64 : _CHARS.indexOf(s.charAt(i - 1));
    c4 = s.charAt(i++) === _PAD ? 64 : _CHARS.indexOf(s.charAt(i - 1));
    if (c1 < 0 || c2 < 0) break;
    n = (c1 << 18) | (c2 << 12) | ((c3 & 63) << 6) | (c4 & 63);
    out += String.fromCharCode((n >> 16) & 0xff);
    if (c3 !== 64 && c3 !== -1) out += String.fromCharCode((n >> 8) & 0xff);
    if (c4 !== 64 && c4 !== -1) out += String.fromCharCode(n & 0xff);
  }
  return out;
};

/* UTF-8 safe wrappers */
const encode = (str) =>
  _base64EncodeASCII(unescape(encodeURIComponent(str)));

const decode = (b64) =>
  decodeURIComponent(escape(_base64DecodeASCII(b64)));

const encodeURLSafe = (str) =>
  encode(str).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/g, "");

const decodeURLSafe = (b64url) => {
  let std = b64url.replace(/-/g, "+").replace(/_/g, "/");
  std = _padBase64(std);
  return decode(std);
};

module.exports = {
  encode,
  decode,
  encodeURLSafe,
  decodeURLSafe,
};
```