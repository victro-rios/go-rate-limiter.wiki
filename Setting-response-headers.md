If you want to return the headers for `429` requests you can use the `Headers` param from the error returned:

```golang
	rateLimiterConfig := ratelimiter.Config{}
	rateLimiter := ratelimiter.New(rateLimiterConfig)

	mux := http.NewServeMux()
    // could be GET/POST or any other method
	mux.HandleFunc("POST /sampleEndpoint", func(w http.ResponseWriter, r *http.Request) {
		// taking request.RemoteAddr as a key
        err := rateLimiter.Consume(r.RemoteAddr, 1)
		if err != nil {
			w.Header().Set("Retry-After", err.Headers.RetryAfter)
			w.Header().Set("X-RateLimit-Limit", err.Headers.X_RateLimit_Limit)
			w.Header().Set("X-RateLimit-Remaining", err.Headers.X_RateLimit_Remaining)
			w.Header().Set("X-RateLimit-Reset", err.Headers.X_RateLimit_Reset)
			w.WriteHeader(http.StatusTooManyRequests)
			w.Write([]byte("Too many requests"))
			return
		}
        // normal behavior 
		w.WriteHeader(http.StatusOK)
		w.Write([]byte("OK"))
	})
```

- `RetryAfter`: Gives you the number of seconds left before you send another request. It should go with `Retry-After` http header.
- `X_RateLimit_Limit`: Gives you the maximum amount of requests that can be processed in the time window. It should go with `X-RateLimit-Limit` http header.
- `X_RateLimit_Remaining`: The number of requests remaining on the time window. It should go with the `X-RateLimit-Remaining` http header.
- `X_Ratelimit_Reset`: Returns the epoch time for the next available refresh. It should go with the `X-RateLimit-Reset` http header.


