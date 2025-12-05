Configuration is not needed to be provided. But, if you need to adjust according to your needs you can change it by setting the following parameters:

- `MaximumBurst int32 (default: 100)`: The maximum number of tokens the bucket can hold.
- `PeriodDurationInSeconds int32 (default: 60)`: The duration for the time window before refilling new tokens.
- `RefillRatePerPeriod int32 (default: 10)`: The maximum amount of tokens that will be added after each period.
- `Verbose bool (default: false)`: Whether or not you want to have logging on server console while using the rate limiter. It is useful for debugging purposes.
- `StoreClient (default: MemoryStoreClient)`: The store client that will keep track of the tokens consumed. It could be `MemoryStoreClient` that won't use a third party client. It could also be `RedisStoreClient` read more at [Redis as store client](https://github.com/victro-rios/go-rate-limiter/wiki/Redis-as-store-client).