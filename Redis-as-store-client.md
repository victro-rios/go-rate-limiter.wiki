In order to use Redis as a store client you just need to pass 3 params to the configuration of the rate limiter:
- Addr: The address of the redis server with ip and port
- Pass: Redis password for the server (default: empty)
- DB: Redis DB instance to be used (default: 0)
After that you have to set the `StoreClient` param on `ratelimiter.Config`.

## Example
The following example is for configuring redis server running on `localhost:6379` with no password and with the default DB.

```golang
	redisStoreClient := ratelimiter.NewRedisStoreClient(ratelimiter.RedisStoreClientConfig{
		Addr:     "localhost:6379",
		Password: "",
		DB:       0,
	})
	rateLimiterConfig := ratelimiter.Config{
		MaximumBurst:            10,
		RefillRatePerPeriod:     5,
		PeriodDurationInSeconds: 60,
		Verbose:                 true,
		StoreClient:             redisStoreClient,
	}
	rateLimiter := ratelimiter.New(rateLimiterConfig)

	mux := http.NewServeMux()
	mux.HandleFunc("POST /api/add", func(w http.ResponseWriter, r *http.Request) {
		ip, _, _ := net.SplitHostPort(r.RemoteAddr)
		err := rateLimiter.Consume(ip, 1)
		if err != nil {
			w.Header().Set("Retry-After", err.Headers.RetryAfter)
			w.Header().Set("X-RateLimit-Limit", err.Headers.X_RateLimit_Limit)
			w.Header().Set("X-RateLimit-Remaining", err.Headers.X_RateLimit_Remaining)
			w.Header().Set("X-RateLimit-Reset", err.Headers.X_RateLimit_Reset)
			w.WriteHeader(err.Code)
			w.Write([]byte(err.Msg))
			return
		}
		w.WriteHeader(http.StatusOK)
		w.Write([]byte("OK"))
	})

	server := http.Server{
		Addr:    ":8080",
		Handler: mux,
	}
	server.ListenAndServe()
```