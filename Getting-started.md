This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-langgraph#readme). The README is the full guide and is always the most current.

## Install

```bash
pip install langgraph-checkpoint-hotkv
```

Python 3.10 or newer, `langgraph-checkpoint` 4.2 or newer.

## Checkpointer

```python
from langgraph.checkpoint.hotkv import HotKVSaver

with HotKVSaver.from_conn_string("hotkv://localhost:6379") as checkpointer:
    graph = builder.compile(checkpointer=checkpointer)
    graph.invoke({"messages": [("user", "hi")]}, {"configurable": {"thread_id": "1"}})
```

With `ainvoke` and `astream` use the async saver:

```python
from langgraph.checkpoint.hotkv import AsyncHotKVSaver

async with AsyncHotKVSaver.from_conn_string("hotkv://localhost:6379") as checkpointer:
    graph = builder.compile(checkpointer=checkpointer)
    await graph.ainvoke(...)
```

`from_conn_string` accepts `hotkv://`, `hotkvs://` (TLS), `redis://` and `rediss://` URLs; extra
keyword arguments go to the HotKV client. To share a connection pool, build the saver yourself:
`HotKVSaver(hotkv.from_url(url))`.

Everything is stored under a key prefix (`langgraph` by default; set `prefix=`), so several
applications or environments can share one server.

### Housekeeping

```python
checkpointer.delete_thread("1")                 # forget a conversation
checkpointer.prune(["1"], strategy="keep_latest")   # keep only the newest checkpoint of a thread
checkpointer.copy_thread("1", "2")              # branch a whole thread
```

`prune` understands LangGraph's `DeltaChannel`: when a thread uses one, it keeps the older
checkpoints the channel needs to rebuild its state, so the state is never silently emptied.
Checkpoints do not expire by themselves. Prune or delete old threads on a schedule.

## Store

```python
from langgraph.store.hotkv import HotKVStore

with HotKVStore.from_conn_string("hotkv://localhost:6379") as store:
    store.put(("users", "ada"), "prefs", {"theme": "dark"})
    store.get(("users", "ada"), "prefs")
    store.search(("users",), filter={"theme": "dark"})
    store.list_namespaces(prefix=("users",))
    graph = builder.compile(checkpointer=checkpointer, store=store)
```

The filter operators are `$eq`, `$ne`, `$gt`, `$gte`, `$lt` and `$lte`. Results come newest first.

### Semantic search

Give the store an embedding model and it indexes what you put, using one HotKV vector index per
namespace:

```python
from langchain.embeddings import init_embeddings

with HotKVStore.from_conn_string(
    "hotkv://localhost:6379",
    index={"dims": 1536, "embed": init_embeddings("openai:text-embedding-3-small")},
) as s:
    s.put(("docs",), "a", {"text": "cats purr and chase mice"})
    s.search(("docs",), query="a pet that hunts", limit=3)    # results carry .score
```

`fields` (default the whole item) and a per-`put` `index=[...]` choose what is embedded;
`index=False` keeps an item out of the index. A filter is applied to the nearest neighbours the
index returns, so a very selective filter on a large namespace can return fewer results than
`limit`.

### Expiry

```python
HotKVStore.from_conn_string(url, ttl={"default_ttl": 60})     # minutes, for every new item
store.put(ns, key, value, ttl=5)                               # or per item
```

A read or search refreshes the clock unless you pass `refresh_ttl=False`.
