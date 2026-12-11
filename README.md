# zipkin for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for zipkin 3.6.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/openzipkin/zipkin
Help / documentation: https://github.com/openzipkin/zipkin
Publisher: fe2131-art

## Package contents

The submitted package (`zipkin-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `zipkin-fe2131art.lang`, `zipkin-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: in this package Zipkin makes no outbound connections and sends nothing to third parties; no analytics or telemetry. Optional upstream integrations are not configured and stay off unless an administrator reconfigures the container: external storage (Elasticsearch/OpenSearch, Cassandra, MySQL) and message collectors (Kafka, RabbitMQ, ActiveMQ, Pulsar, Scribe on port 9410, not published). Instrumented applications on the LAN connect in to submit spans. There is no authentication and no default account; plain HTTP, trusted LAN only, never expose it to the internet. Spans are kept in in-memory storage only and all traces are lost on restart.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: in this package Zipkin makes no outbound connections and sends nothing to third parties; no analytics or telemetry. Optional upstream integrations are not configured and stay off unless an administrator reconfigures the container: external storage (Elasticsearch/OpenSearch, Cassandra, MySQL) and message collectors (Kafka, RabbitMQ, ActiveMQ, Pulsar, Scribe on port 9410, not published). Instrumented applications on the LAN connect in to submit spans. There is no authentication and no default account; plain HTTP, trusted LAN only, never expose it to the internet. Spans are kept in in-memory storage only and all traces are lost on restart.
