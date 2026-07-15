By default uwebsockets.js returns the client's IP in ipv6 format
This small piece of code will allow you to get IPV4 from IPV6


helper/ip.js
```js

const {Address6, Address4} = require('ip-address');

exports.isValidIpv4 = function (ip) {
	return Address4.isValid(ip);
};

exports.isValidIpv6 = function (ip) {
	return Address6.isValid(ip);
};

/**
 * @param {string} ip
 * @return {string}
 */
exports.toLong = function (ip) {
	try {
		if (Address4.isValid(ip)) {
			return new Address4(ip).bigInt().toString();
		}
		if (Address6.isValid(ip)) {
			return new Address6(ip).bigInt().toString();
		}
	} catch (e) {}
	return '0';
}

exports.isValidIp = function (ip) {
	if (!ip) {
		return false
	}
	return this.isValidIpv4(ip) || this.isValidIpv6(ip);
};

const parseIpv6 = (ip6str) => {
	const str = ip6str.toString();
	const ar = [];
	for (var i = 0; i < 8; i++) ar[i] = 0;
	if (str === '::') return ar;
	const sar = str.split(':');
	let slen = sar.length;
	if (slen > 8) slen = 8;
	let j = 0;
	i = 0;
	for (i = 0; i < slen; i++) {
		if (i && sar[i] === '') {
			j = 9 - slen + i;
			continue;
		}
		ar[j] = parseInt(`0x0${sar[i]}`);
		j++;
	}
	return ar;
};

exports.convertIpv6toIpv4 = function (ip, force = false) {
	if (this.isValidIpv4(ip)) {
		return ip;
	}
	if (force === true || /0000:0000:0000:0000:0000:/.test(ip)) {
		const ip6parsed = parseIpv6(ip);
		return `${ip6parsed[6] >> 8}.${ip6parsed[6] & 0xff}.${ip6parsed[7] >> 8}.${ip6parsed[7] & 0xff}`;
	}

	return ip;
};

exports.getFullIpv6 = function (ip) {
	if (this.isValidIpv6(ip)) {
		if (ip.indexOf('::') !== -1) {
			let ipv6Parts = ip.split(':');
			let ipv6PartsFiltered = ipv6Parts.filter((currentValue) => currentValue !== '');
			let zeroPartsCount = 8 - ipv6PartsFiltered.length;
			let zeroParts = ':0000'.repeat(zeroPartsCount);

			if (ip.indexOf('::') !== ip.length) {
				zeroParts += ':';
			}

			ip = ip.split('::').join(zeroParts);
		}

		let ipv6Parts = ip.split(':');
		let fullIpv6Parts = [];

		ipv6Parts.forEach(function (item, i, arr) {
			if (item.length === 4) {
				fullIpv6Parts.push(item);
				return;
			}

			if (item.length > 0) {
				let fullItem = item;
				for (let i = fullItem.length; i < 4; i++) {
					fullItem = '0' + fullItem;
				}

				fullIpv6Parts.push(fullItem);
			}
		});

		return fullIpv6Parts.join(':');
	}

	return ip;
};

```
