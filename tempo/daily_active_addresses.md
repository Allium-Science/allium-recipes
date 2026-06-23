# Daily Active Addresses (Tempo Andantino)
#
# What it does: Counts the number of unique addresses that sent at least one
# transaction per day on the Tempo Andantino testnet. A simple way to track
# network activity / user growth over time.
#
# Note: Verify column names against the current schema docs
# (https://docs.allium.so) before production use — this repo is actively changing.

## Daily active addresses

```sql
select
    date(block_timestamp) as date,
    count(distinct from_address) as active_addresses
from tempo_andantino.raw.transactions
group by all
order by 1 desc;
```
