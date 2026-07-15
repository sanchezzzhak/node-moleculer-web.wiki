
```js
// services/cache.service.js
const { Service } = require('moleculer');
const MemCached = require('memcached');

class CacheService extends Service {
  #cache = null;

  static EVENT_FAILURE = 'failure';
  static EVENT_RECONNECTING = 'reconnecting';

  set adapter(adapter) {
    this.#cache = adapter;
  }

  get adapter() {
    return this.#cache;
  }

  constructor(broker) {
    super(broker);
    this.parseServiceSchema({
      name: 'cache',
      started: this.startedService,
      stopped: this.stoppedService,
      events: {
        async 'cache.set'(cxt) {
          const { key, data, exp } = cxt.params ?? cxt;
          return await this.#set('' + key, data, exp);
        },
      },
      actions: {
        /**
         * @param cxt
         * @return {Promise<*>}
         */
        async set(cxt) {
          const { key, data, exp } = cxt.params;
          return await this.#set('' + key, data, exp);
        },
        /**
         * @param cxt
         * @return {Promise<*>}
         */
        async get(cxt) {
          const { key } = cxt.params;
          return await this.#get(String(key));
        },
        /**
         * @param cxt
         * @return {Promise<*>}
         */
        async remove(cxt) {
          const { key } = cxt.params;
          return await this.#remove(String(key));
        },
      },
    });
  }

  async stoppedService() {
    this.#cache?.end();
  }

  startedService() {
    // the config process.env.MEMCACHE_URL.split(' ');
    this.#cache = new MemCached(['127.0.0.1:11211'], {
      poolSize: 100,
      idle: 1000,
      keyCompression: false,
    });
    this.#cache
      .on(CacheService.EVENT_FAILURE, (details) => {
        this.broker.logger.error(
          `Cache: Server ${details.server} went down due to: ${details.messages.join('')}`,
        );
      })
      .on(CacheService.EVENT_RECONNECTING, (details) => {
        this.broker.logger.info(
          `Cache: Total downtime caused by server ${details.server} : ${details.totalDownTime} ms`,
        );
      });
  }

  /**
   * @param {String} key
   * @param {*} val
   * @param {Number} expTime
   * @returns {Promise<any>}
   */
  #set(key, val, expTime = 3600) {
    return new Promise((resolve, reject) => {
      this.adapter.set(key, val, expTime, (err) => {
        if (err) {
          reject(err);
        } else {
          resolve(null);
        }
      });
    });
  }

  /**
   * @param {String} key
   * @returns {Promise<any>}
   */
  #remove(key) {
    return new Promise((resolve, reject) => {
      this.adapter.del(key, (err, result) => {
        if (err) {
          reject(err);
        } else {
          resolve(result);
        }
      });
    });
  }

  /**
   * @param {String} key
   * @returns {Promise<any>}
   */
  #get(key) {
    return new Promise((resolve, reject) => {
      this.adapter.get(key, (err, result) => {
        if (err) {
          reject(err);
        } else {
          resolve(result);
        }
      });
    });
  }

  #end() {
    this.adapter.end();
  }
}

module.exports = CacheService;
```