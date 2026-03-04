Provide your CLI command here:

```bash
jq -r 'select(.symbol=="TLSA") | .order_id' ./transaction-log.txt \
    | xargs -I {} curl -s "https://example.com/api{}" \
    > ./output.txt
```
