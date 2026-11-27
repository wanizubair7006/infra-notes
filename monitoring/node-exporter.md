# node_exporter scrape

Bind to loopback, scrape locally, ship with the agent. Do not expose 9100 publicly.

    node_exporter --web.listen-address=127.0.0.1:9100

Alert on disk fill rate and on the agent going silent. Silence is the interesting
signal, not the graph going up.
