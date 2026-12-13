# Review rules

- This is a public repository. Flag any committed secret, token, private key, `.env` content, internal hostname, private or tailnet IP (10.x, 172.16–31.x, 192.168.x, 100.64–127.x), or personal data.
- Prioritise correctness, security, error handling, resource leaks and concurrency over style.
- Flag new network-facing code that lacks authentication, input validation or timeouts.
- Skip formatting and naming nits; formatters and CI handle those.
