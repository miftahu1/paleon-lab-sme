# Site 4 reconciliation

Reviewed against baseline `796ca86`.

- Public DNS returned `v=DMARC1; p=none`. The answer key and docs now match.
- The apex and legacy roots redirected HTTP to HTTPS. Both served the same
  expired certificate and failed strict certificate verification as self-signed.
  With verification disabled, each returned its committed page byte for byte.
- The public Server header advertised `nginx/1.14.0`. The deployed Nginx
  binary reported `1.28.3`.
- `socat` listened on TCP 3389 and the security group allowed public IPv4 ingress.
  The documented `dummy-rdp.service` unit was absent. External TCP reachability
  remains unverified in this review.
- The 914-byte deployed backup matched the repository fixture by SHA-256.
  The expected public HTTP status for the fixture URL remains unverified.
- The local validator passed its file-presence checks. AWS confirmed that the
  temporary desktop SSH rule was revoked.
