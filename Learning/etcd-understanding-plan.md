# etcd Understanding Plan

The right way to start contributing to etcd is to stop thinking of it as "just a key-value store" and instead hold this model:

`client/gRPC -> request validation -> EtcdServer -> raft/read path -> apply path -> MVCC backend -> watch/lease/auth side systems`

For this repo, the most useful boot path is:

- [server/main.go](/Users/nikitazigman/code/open_source/etcd/server/main.go#L30)
- [server/etcdmain/etcd.go](/Users/nikitazigman/code/open_source/etcd/server/etcdmain/etcd.go#L43)
- [server/embed/etcd.go](/Users/nikitazigman/code/open_source/etcd/server/embed/etcd.go#L107)
- [server/etcdserver/server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/server.go#L299)

`server/main.go` is only a wrapper. Real startup begins in `etcdmain`, which parses config and calls `embed.StartEtcd`. `embed.StartEtcd` wires listeners and builds `config.ServerConfig`, then `etcdserver.NewServer` builds the real server: raft node, transport, MVCC store, lessor, auth store, compactor, alarms. That constructor is the best "system assembly" file in the repo.

For request flow, start here:

- [server/etcdserver/api/v3rpc/key.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/key.go#L40)
- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go#L107)
- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go#L875)
- [server/etcdserver/raft.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/raft.go#L171)
- [server/etcdserver/server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/server.go#L1185)
- [server/etcdserver/apply/uber_applier.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/apply/uber_applier.go#L82)

That gives you the core split:

- Reads like `Range` can be linearizable and go through the raft read-index path via `linearizableReadNotify` in [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go#L1240).
- Writes like `Put`, `DeleteRange`, write `Txn`, `LeaseGrant` become `InternalRaftRequest`s, are marshaled, proposed through raft, committed, then applied by the applier stack.

The storage mental model is:

- MVCC API and revisions: [server/storage/mvcc/kv.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/kv.go#L38)
- Watch machinery: [server/storage/mvcc/watchable_store.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/watchable_store.go#L55)
- Lease subsystem: [server/lease/lessor.go](/Users/nikitazigman/code/open_source/etcd/server/lease/lessor.go#L82)
- Watch gRPC bridge: [server/etcdserver/api/v3rpc/watch.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/watch.go#L59)

## Important Truths

- etcd is a replicated log first, KV store second.
- MVCC revision is a core concept. Reads, watches, compaction, and transactions all revolve around revisions.
- Leases are not a separate database. They are tightly coupled to keys and deletes.
- Watches are not simple subscriptions. They have sync and unsynced states, replay, compaction boundaries, and backpressure handling.

## Local Cluster Use Cases

### 1. Plain write and read

Use your local 3-node Procfile cluster in [Procfile](/Users/nikitazigman/code/open_source/etcd/Procfile#L4).

```bash
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 put foo bar
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 get foo -w json
```

Read path:

`v3rpc/key.go -> EtcdServer.Put/Range -> raftRequest or linearizableReadNotify`

### 2. Revision-aware reads

```bash
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 put foo v1
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 put foo v2
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 get foo --rev=2 -w json
```

This is the easiest way to feel MVCC instead of just reading about it.

### 3. Transaction compare-and-swap

```bash
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 txn
```

Then interactively do compare/version and put branches.

Read:

- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go#L188)
- [server/etcdserver/api/v3rpc/key.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/key.go#L86)

### 4. Watch a key or prefix

Terminal 1:

```bash
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 watch --prefix /demo/
```

Terminal 2:

```bash
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 put /demo/a 1
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 put /demo/b 2
```

Read:

- [server/etcdserver/api/v3rpc/watch.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/watch.go#L162)
- [server/storage/mvcc/watchable_store.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/watchable_store.go#L127)

### 5. Lease-backed ephemeral key

```bash
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 lease grant 10
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 put /ephemeral/x alive --lease=<hex-lease-id>
ETCDCTL_API=3 bin/etcdctl --endpoints=http://127.0.0.1:2379 get /ephemeral/x
```

Then let it expire and watch deletion.

Read:

- [server/lease/lessor.go](/Users/nikitazigman/code/open_source/etcd/server/lease/lessor.go#L143)
- [server/storage/mvcc/watchable_store.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/watchable_store.go#L104)

### 6. Compaction and watch error behavior

Create many revisions, compact, then start a watch from an old revision.

This teaches one of the most important etcd invariants: history is finite.

Read:

- [server/storage/mvcc/kv.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/kv.go#L125)
- [server/etcdserver/apply/uber_applier.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/apply/uber_applier.go#L143)

### 7. Membership and learner flow

Your Procfile already documents this in comments:

- [Procfile](/Users/nikitazigman/code/open_source/etcd/Procfile#L13)

This is a very good distributed systems exercise because it touches raft config changes, catch-up, and promotion.

### 8. Auth flow

Create root user and role, enable auth, retry reads with and without creds.

Read:

- [server/etcdserver/api/v3rpc/auth.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/auth.go)
- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go#L900)

## Reading Order

1. [README.md](/Users/nikitazigman/code/open_source/etcd/README.md)
2. [CONTRIBUTING.md](/Users/nikitazigman/code/open_source/etcd/CONTRIBUTING.md)
3. [server/etcdmain/etcd.go](/Users/nikitazigman/code/open_source/etcd/server/etcdmain/etcd.go)
4. [server/embed/etcd.go](/Users/nikitazigman/code/open_source/etcd/server/embed/etcd.go)
5. [server/etcdserver/server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/server.go)
6. [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go)
7. [server/etcdserver/raft.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/raft.go)
8. [server/storage/mvcc](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc)
9. [server/lease](/Users/nikitazigman/code/open_source/etcd/server/lease)
10. [tests/integration](/Users/nikitazigman/code/open_source/etcd/tests/integration) and [tests/e2e](/Users/nikitazigman/code/open_source/etcd/tests/e2e)

## Good First Contribution Areas

- request validation and error handling in `v3rpc`
- `etcdctl` command behavior
- watch, lease, and auth integration tests
- small MVCC bugs with focused tests
- flaky tests in [tests/integration](/Users/nikitazigman/code/open_source/etcd/tests/integration) or [tests/e2e](/Users/nikitazigman/code/open_source/etcd/tests/e2e)

## Next Step

Pick one use case, for example `put/get`, and walk it end-to-end in the code, function by function, until the bytes hit the backend.
