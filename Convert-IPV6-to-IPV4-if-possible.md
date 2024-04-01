By default uwebsockets.js returns the client's IP in ipv6 format
This small piece of code will allow you to get IPV4 from IPV6


helper/ip.js
```js
exports.convertIpv6toIpv4 = function(ip, force = false) {
  if (this.isValidIpv4(ip)){
    return ip;
  }
  if (force === true || /0000:0000:0000:0000:0000:/.test(ip)) {
    const ip6parsed = parseIpv6(ip);
    return `${ip6parsed[6] >> 8}.${ip6parsed[6] & 0xff}.${ip6parsed[7] >> 8}.${ip6parsed[7] & 0xff}`;
  }

  return ip;
}

exports.isValidIpv4 = function (ip) {
  let ipv4_pattern = /^(\d?\d?\d)\.(\d?\d?\d)\.(\d?\d?\d)\.(\d?\d?\d)$/;
  if (!ipv4_pattern.test(ip)) {
    return false;
  }
  let token = ip.split('.');
  return (
    token[0] <= 255 && token[1] <= 255 && token[2] <= 255 && token[3] <= 255
  );
};

exports.isValidIpv6 = function (ip) {
  let ipv6_pattern = /^::|^::1|^([a-fA-F0-9]{1,4}::?){1,7}([a-fA-F0-9]{1,4})$/;
  return ipv6_pattern.test(ip);
};

exports.isValidIp = function (ip) {
  return this.isValidIpv4(ip) || this.isValidIpv6(ip);
};

```
