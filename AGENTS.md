# AGENTS.md — uri-pot/pay-uripot-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-uripot-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/uripot.com/pay-uripot-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
