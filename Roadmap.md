# Roadmap

* Finish the blockchain.info driver over https://jsonp.afeld.me/
* Switched from node http/https to https://github.com/visionmedia/superagent
* Write documentation (Add a https://saucelabs.com/ badge), use bitcore's readme as a reference for our readme, then use (jsdoc or docco) for interface documentation
* Fix the bugs and todos.
* Resolve @loon3's [TXID encoding](https://github.com/loon3/dz-view/blob/master/example-txs.md) bug (perhaps affecting addresses as well)
* Renovate the Ruby and javascript session to consolidate session authentication from the recipient into a single message
* Implement the the spv driver
* GUI. Investigate https://www.npmjs.com/package/level-browserify for caching