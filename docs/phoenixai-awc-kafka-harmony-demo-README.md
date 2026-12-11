# PhoenixAI on Anywhere Cloud: Kafka + Harmony demo

Load live events from Kafka (Streams Messaging) into PhoenixAI, keep history in a Harmony Iceberg
table, join both in one query, and ask questions about the data from an AI assistant over MCP.

```
Kafka --Routine Load--> goes02_awc_demo.orders_live ----+
                                                        +--> one SQL join --> MCP --> AI assistant
Harmony (Iceberg REST) --> harmony.demo.orders_history -+
```

Values below are for `goes02-aws-awc-proj`. Replace them for your environment.

## Prerequisites

- PhoenixAI running on AWC, with the database `goes02_awc_demo`.
- A Kafka cluster in Streams Messaging, with its client bundle (`oauth-ca.crt`, `ca-bundle.crt`).
- A Harmony catalog (`harmonycatalog`).
- An Anywhere Cloud access key (client ID and secret) that can use Kafka and Harmony.
- `kcat` (built with `sasl_oauthbearer`), `curl`, `jq`, `openssl`. On macOS: `brew install kcat jq`.

SQL runs in the PhoenixAI SQL editor. Shell commands run in one terminal, in the directory that holds  
the client bundle. Keep using that terminal so the variables stay set.

## 1. Set variables

Console - Anywhere Cloud console URL  
Kafka Broker - Anywhere Cloud console > Streams Messaging > Clusters > your cluster > Client Configurations > external.properties > Copy the bootstrap.servers URL  
Harmony - Anywhere Cloud console > Harmony Catalog > Open Harmony Catalog API Explorer > Copy the Server URL

```bash
export CONSOLE=https://console.goes02-aws-awc-proj.demos.cloudera-labs.com
export TOKEN_URL=$CONSOLE/api/v1/auth/access-keys/token
export KAFKA_BROKER=goes02-streaming-kafka.goes02-streaming.demos.cloudera-labs.com:8443
export KAFKA_TOPIC=orders
export HARMONY=https://goes02-harmony-harmony-catalog-api.goes02-harmony.demos.cloudera-labs.com
export HARMONY_CATALOG=harmonycatalog
export CLIENT_ID=<access-key-id>
printf 'client secret: '; read -rs CLIENT_SECRET; echo; export CLIENT_SECRET
```

Never commit the client secret.

## 2. Check PhoenixAI

```sql
SHOW DATABASES;
SHOW COMPUTE NODES;
```

`goes02_awc_demo` is listed and every compute node has `Alive = true`.

## 3. Kafka

### Build the trust file

The broker certificate is issued by Let's Encrypt, but the downloaded `ca-bundle.crt` holds only the
Cloudera internal CA. `oauth-ca.crt` is the Let's Encrypt CA, so join the two. `kcat` and `curl` below
use this file.

```bash
cat oauth-ca.crt ca-bundle.crt > new-bundle.crt
```

Optional check:

```bash
openssl x509 -in oauth-ca.crt -noout -subject -issuer   # expect Let's Encrypt / ISRG
openssl s_client -connect "${KAFKA_BROKER%:*}" -servername "${KAFKA_BROKER%:*}" \
  -CAfile new-bundle.crt </dev/null 2>&1 | grep 'Verify return code'   # expect 0 (ok)
```

If the code is not `0` on macOS, use `cp /etc/ssl/cert.pem new-bundle.crt` instead.

### Connect

```bash
KCAT_OPTS=(-b "$KAFKA_BROKER"
  -X security.protocol=SASL_SSL
  -X ssl.ca.location=new-bundle.crt
  -X https.ca.location=new-bundle.crt
  -X sasl.mechanism=OAUTHBEARER
  -X sasl.oauthbearer.method=oidc
  -X sasl.oauthbearer.client.id="$CLIENT_ID"
  -X sasl.oauthbearer.client.secret="$CLIENT_SECRET"
  -X sasl.oauthbearer.token.endpoint.url="$TOKEN_URL")

kcat "${KCAT_OPTS[@]}" -L -m 15000
```

The listing shows the brokers.

### Create the topic and produce events

In the console, create the topic: Streams Messaging, Topics, Create topic. Name `orders`.

Run the producer and leave it running. Use another terminal for anything else, and set the variables
and `KCAT_OPTS` there too.

```bash
while true; do
  c=$((RANDOM % 20)); a="$((RANDOM % 200)).$((RANDOM % 100))"
  printf '{"order_id":%s,"customer_id":"cust-%s","order_ts":"%s","status":"NEW","payment_method":"card","amount":%s}\n' \
    "$(date +%s)" "$c" "$(date -u '+%Y-%m-%d %H:%M:%S')" "$a" \
  | kcat "${KCAT_OPTS[@]}" -P -t "$KAFKA_TOPIC"
  sleep 1
done
```

One order per second, 20 customers (`cust-0` to `cust-19`). `order_ts` is UTC.

Check the topic from another terminal:

```bash
kcat "${KCAT_OPTS[@]}" -C -t "$KAFKA_TOPIC" -o end -c 3
```

Three JSON messages arrive within a few seconds while the producer runs.

## 4. Load Kafka into PhoenixAI

Replace `<client-id>` and `<client-secret>`.

```sql
CREATE TABLE IF NOT EXISTS goes02_awc_demo.orders_live (
  order_id BIGINT, customer_id VARCHAR(64), order_ts DATETIME,
  status VARCHAR(32), payment_method VARCHAR(32), amount DOUBLE
) DUPLICATE KEY (order_id) DISTRIBUTED BY HASH(order_id);

CREATE ROUTINE LOAD goes02_awc_demo.orders_live_load ON orders_live
COLUMNS (order_id, customer_id, order_ts, status, payment_method, amount)
PROPERTIES (
  "format" = "json",
  "jsonpaths" = "[\"$.order_id\",\"$.customer_id\",\"$.order_ts\",\"$.status\",\"$.payment_method\",\"$.amount\"]",
  "desired_concurrent_number" = "3",
  "max_batch_interval" = "5",
  "max_error_number" = "10"
)
FROM KAFKA (
  "kafka_broker_list" = "goes02-streaming-kafka.goes02-streaming.demos.cloudera-labs.com:8443",
  "kafka_topic" = "orders",
  "property.kafka_default_offsets" = "OFFSET_BEGINNING",
  "property.security.protocol" = "SASL_SSL",
  "property.sasl.mechanism" = "OAUTHBEARER",
  "property.sasl.oauthbearer.method" = "oidc",
  "property.sasl.oauthbearer.client.id" = "<client-id>",
  "property.sasl.oauthbearer.client.secret" = "<client-secret>",
  "property.sasl.oauthbearer.token.endpoint.url" = "https://console.goes02-aws-awc-proj.demos.cloudera-labs.com/api/v1/auth/access-keys/token"
);
```

Run the `CREATE TABLE` first. Do not set `ssl.ca.location` on the job: the PhoenixAI pods already trust
Let's Encrypt, and a custom file would replace that trust store. `OFFSET_BEGINNING` loads every message
already on the topic, including those from earlier producer runs; use `OFFSET_END` to load only new
ones.

The secret is stored in the job and appears in `SHOW ROUTINE LOAD`. Do not share screenshots of it.

Check:

```sql
SHOW ROUTINE LOAD FOR goes02_awc_demo.orders_live_load;
SELECT COUNT(*), MAX(order_ts) FROM goes02_awc_demo.orders_live;
```

`State` is `RUNNING`, and while the producer runs the count keeps growing and `MAX(order_ts)` is
within seconds of the current UTC time (`SELECT NOW();`).

## 5. Connect Harmony Catalog

Get a token and check the catalog:

```bash
TOKEN=$(curl -s --cacert new-bundle.crt -u "$CLIENT_ID:$CLIENT_SECRET" \
  -d grant_type=client_credentials "$TOKEN_URL" | jq -r .access_token)

curl -s -H "Authorization: Bearer $TOKEN" "$HARMONY/api/management/v1/catalogs"
curl -s -H "Authorization: Bearer $TOKEN" "$HARMONY/api/catalog/v1/config?warehouse=$HARMONY_CATALOG"
echo "$TOKEN"
```

The catalogs call lists `harmonycatalog`, and the config call returns `"prefix": "harmonycatalog"`.
Paste the printed token in place of `<jwt>`.

`aws.s3.endpoint` is the storage proxy address: use the `endpointInternal` value in the catalog's
`storageConfigInfo` from the catalogs call. Both `aws.s3.*` properties are required. Without them the
coordinator writes Iceberg metadata straight to AWS S3 instead of the proxy, and the `INSERT` in
section 6 fails with a region error.

```sql
CREATE EXTERNAL CATALOG harmony
PROPERTIES (
  "type" = "iceberg",
  "iceberg.catalog.type" = "rest",
  "iceberg.catalog.uri" = "https://goes02-harmony-harmony-catalog-api.goes02-harmony.demos.cloudera-labs.com/api/catalog",
  "iceberg.catalog.warehouse" = "harmonycatalog",
  "iceberg.catalog.security" = "oauth2",
  "iceberg.catalog.oauth2.token" = "<jwt>",
  "iceberg.catalog.vended-credentials-enabled" = "true",
  "aws.s3.endpoint" = "http://proxinator.abs.svc.cluster.local:9000",
  "aws.s3.enable_path_style_access" = "true"
);

SHOW DATABASES FROM harmony;
```

The token is valid for one hour. When Harmony queries return 401, drop and recreate the catalog with a
new token:

```sql
DROP CATALOG harmony;
```

## 6. Create the history table

```sql
CREATE DATABASE IF NOT EXISTS harmony.demo;

CREATE TABLE IF NOT EXISTS harmony.demo.orders_history (
  order_id BIGINT, customer_id VARCHAR(64), order_ts DATETIME, amount DOUBLE
);

INSERT INTO harmony.demo.orders_history
SELECT order_id, customer_id, order_ts, amount
FROM goes02_awc_demo.orders_live
WHERE order_ts < NOW() - INTERVAL 10 MINUTE;

SELECT COUNT(*) FROM harmony.demo.orders_history;
```

The count is greater than zero. Let the producer run for more than 10 minutes first. Rerunning the
`INSERT` adds the same rows again.

## 7. Join live and history

```sql
SELECT l.customer_id,
       COUNT(*) AS orders_last_5_min,
       h.lifetime_orders
FROM goes02_awc_demo.orders_live l
JOIN (SELECT customer_id, COUNT(*) AS lifetime_orders
      FROM harmony.demo.orders_history GROUP BY customer_id) h
  ON l.customer_id = h.customer_id
WHERE l.order_ts > NOW() - INTERVAL 5 MINUTE
GROUP BY l.customer_id, h.lifetime_orders
ORDER BY orders_last_5_min DESC;
```

One row per customer that has orders in the last 5 minutes and in history. The producer must be
running, or the 5-minute window is empty.

## 8. Query from an AI assistant (MCP)

In Grok Build / Cursor, open **Customize > MCP servers** and add:

```json
{
  "mcpServers": {
    "phoenixai-anywhere": {
      "url": "https://goes02-phoenixai-2-phoenixai.goes02-phoenixai-2.demos.cloudera-labs.com/mcp/anywhere"
    },
    "phoenixai-kube-anywhere": {
      "url": "https://goes02-phoenixai-2-phoenixai.goes02-phoenixai-2.demos.cloudera-labs.com/mcp/clusters/c00m-goes02-phoen-187078/kube-anywhere"
    }
  }
}
```

Sign in to each server; they are separate. The cluster path is `/mcp/clusters/<namespace>/<instance>`.

| Server | Use it for |
|---|---|
| `phoenixai-anywhere` | Cluster state: pods, logs, commands. No SQL on tables. |
| `phoenixai-kube-anywhere` | Read-only SQL on the cluster, as the user who signed in. One statement per call. |

Name the server in the question. Example:

> On the phoenixai-kube-anywhere server, compare the last 5 minutes of orders with each customer's order count in orders history. Run one statement.

The assistant returns one row per customer with `orders_last_5_min` and `lifetime_orders`.

## Clean up

```sql
STOP ROUTINE LOAD FOR goes02_awc_demo.orders_live_load;
DROP TABLE goes02_awc_demo.orders_live;
DROP TABLE harmony.demo.orders_history;
DROP CATALOG harmony;
```

Stop the producer with Ctrl-C.

---
