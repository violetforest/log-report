There is an Apache-style access log at `/app/access.log` in your working directory.
Parse it and write a short JSON summary to `/app/report.json`.

The report must be a single JSON object with exactly these three keys:

- `total_requests` - the total number of request lines in the log, as an integer.
- `unique_ips` - the number of distinct client IP addresses, as an integer. The
  client IP is the first whitespace-separated field of each line.
- `top_path` - the request path that appears most often, as a string taken from
  the request line (for example `/index.html`).

Success criteria:

1. A file exists at `/app/report.json` and contains a valid JSON object.
2. `total_requests` equals the number of request lines in the log.
3. `unique_ips` equals the count of distinct client IP addresses.
4. `top_path` equals the most frequently requested path.
