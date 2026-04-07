# Serializable `get` Flow In etcd

This guide explains the flow of a simple serializable read in etcd:

```bash
ETCDCTL_API=3 bin/etcdctl get foo --consistency=s
```

The goal is to make the codebase easier to navigate and easier to reason about.

The style of this guide is intentional:

- start with the big picture
- explain the difference between `serializable` and `linearizable`
- describe the algorithm at a high level
- split the walkthrough into client flow and server flow
- end with a file map so you can jump around the code quickly

## Big Picture

The most useful mental model for this request is:

`CLI -> clientv3 -> gRPC Range RPC -> v3rpc handler -> EtcdServer.Range -> txn.Range -> MVCC index -> Bolt backend -> response`

For a serializable read, the important fact is:

- the request does not go through the raft `ReadIndex` path
- the request reads from the local member's MVCC snapshot
- the response can be stale compared with the latest cluster state

That is why serializable reads are simpler than linearizable reads.

If you remember only one thing, remember this:

`serializable get` is a local read from a consistent local MVCC snapshot, not a raft-coordinated read.

## Linearizable vs Serializable

Before reading the code, it helps to separate the two read modes clearly.

### Serializable read

A serializable read asks:

`What does this member currently know about key foo?`

Properties:

- fast
- local
- no raft `ReadIndex` barrier
- can return stale data

In code, the key branch is in [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go):

`EtcdServer.Range` only enters the raft-based read path when `r.Serializable` is false.

### Linearizable read

A linearizable read asks:

`What is the latest value of foo that is safe to return according to raft leadership and commit state?`

Properties:

- stronger consistency
- involves raft `ReadIndex`
- waits until the local node is caught up enough to serve the read safely
- usually slower than serializable

The raft-specific code is mainly in:

- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go)
- [server/etcdserver/raft.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/raft.go)

This guide focuses on the serializable path. I mention linearizable reads only to help you see what is intentionally skipped.

## The Big Algorithm

Here is the big picture algorithm for a serializable `get`.

1. `etcdctl get foo --consistency=s` parses flags and builds a client request.
2. The client converts the request into a protobuf `RangeRequest`.
3. The client sends the gRPC `Range` RPC to etcd.
4. The gRPC handler validates the request and forwards it to `EtcdServer.Range`.
5. Because the request is serializable, etcd skips the raft `ReadIndex` path.
6. etcd checks auth and then runs `txn.Range`.
7. `txn.Range` opens an MVCC read transaction.
8. The MVCC layer looks up the matching revision in the in-memory index.
9. The MVCC layer fetches the actual serialized value from the backend.
10. etcd assembles a `RangeResponse`.
11. The response travels back through gRPC to the client and `etcdctl` prints it.

The most important split in the algorithm is:

- coordination and API logic live in `v3rpc` and `EtcdServer`
- actual key lookup lives in `txn` and `mvcc`

## Flow 1: Client Flow

This section explains what happens from `etcdctl` until the gRPC request is sent.

## Step 1: The CLI entrypoint

Start here:

- [etcdctl/ctlv3/command/get_command.go](/Users/nikitazigman/code/open_source/etcd/etcdctl/ctlv3/command/get_command.go)

The entry function is:

```go
func getCommandFunc(cmd *cobra.Command, args []string)
```

What this code is responsible for:

- parsing command arguments
- building `clientv3.OpOption`s
- turning `--consistency=s` into `clientv3.WithSerializable()`
- calling the client

The important line is conceptually:

```go
mustClientFromCmd(cmd).Get(ctx, key, opts...)
```

That is the moment where the CLI hands the request to the client library.

## Step 2: Build the client

To understand where the client comes from, read:

- [etcdctl/ctlv3/command/global.go](/Users/nikitazigman/code/open_source/etcd/etcdctl/ctlv3/command/global.go)
- [client/v3/client.go](/Users/nikitazigman/code/open_source/etcd/client/v3/client.go)

What this layer is responsible for:

- loading endpoint and TLS/auth config
- creating `clientv3.Config`
- constructing `*clientv3.Client`
- wiring sub-clients like `KV`, `Lease`, `Watcher`, `Auth`

The main mental model is:

- `mustClientFromCmd` returns `*clientv3.Client`
- `clientv3.New(...)` constructs the client
- inside `newClient(...)`, etcd wires `client.KV = NewKV(client)`

That is why `client.Get(...)` works even though the method is implemented on the KV sub-client.

## Step 3: Call the KV client

Now open:

- [client/v3/kv.go](/Users/nikitazigman/code/open_source/etcd/client/v3/kv.go)

The important method is:

```go
func (kv *kv) Get(ctx context.Context, key string, opts ...OpOption) (*GetResponse, error)
```

What this code is responsible for:

- turning `Get(...)` into a generic operation
- routing that operation into `Do(...)`

Conceptually:

```go
Get -> OpGet -> Do
```

So the client `Get` method is a thin wrapper, not the main request builder.

## Step 4: Build the protobuf request

Now open:

- [client/v3/op.go](/Users/nikitazigman/code/open_source/etcd/client/v3/op.go)

This file is responsible for:

- building client operations like `OpGet`
- applying request options like `WithSerializable`, `WithRev`, `WithPrefix`
- converting the operation into protobuf requests

The key functions are:

- `OpGet(...)`
- `WithSerializable()`
- `toRangeRequest()`

This is where the client-side data shape becomes explicit:

- key
- range end
- revision
- serializable flag
- sort and filter options

For a simple serializable `get foo`, the important result is a protobuf `RangeRequest` with:

- `Key = "foo"`
- `Serializable = true`

## Step 5: Send the gRPC request

The actual send happens in:

- [client/v3/kv.go](/Users/nikitazigman/code/open_source/etcd/client/v3/kv.go)

Inside `Do(...)`, for range requests, the client calls:

```go
kv.remote.Range(ctx, op.toRangeRequest(), kv.callOpts...)
```

What this code is responsible for:

- using the generated gRPC stub
- sending the `Range` RPC to the etcd server

At this point the client flow is done. The next stage is server-side handling.

## Client Flow Summary

Here is the client flow in one line:

`get_command.go -> global.go -> client.go -> kv.go -> op.go -> gRPC Range`

And here is the data flow:

- CLI args become `OpOption`s
- `OpOption`s become a `clientv3.Op`
- `clientv3.Op` becomes `pb.RangeRequest`
- `pb.RangeRequest` is sent over gRPC

## Flow 2: Server Flow

This section explains what happens after the server receives the `Range` RPC.

## Step 1: gRPC service registration

Before the request can be handled, the server has to register the KV service.

Start here:

- [server/embed/serve.go](/Users/nikitazigman/code/open_source/etcd/server/embed/serve.go)
- [server/etcdserver/api/v3rpc/grpc.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/grpc.go)

The important mental model is:

- `embed` builds the gRPC server
- `v3rpc.Server(...)` registers the API services
- the KV gRPC service is backed by `EtcdServer`

The actual registration is:

```go
pb.RegisterKVServer(grpcServer, NewQuotaKVServer(s))
```

That means the registered service is a wrapper around the real KV handler.

## Step 2: KV wrapper and KV handler

Now open:

- [server/etcdserver/api/v3rpc/quota.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/quota.go)
- [server/etcdserver/api/v3rpc/key.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/key.go)

This is the layering:

`quotaKVServer -> kvServer -> EtcdServer`

What each part is responsible for:

- `quotaKVServer`: quota checks for write RPCs
- `kvServer`: gRPC adapter for KV methods like `Range`, `Put`, `Txn`
- `EtcdServer`: the real server logic

For `Range`, the important function is:

```go
func (s *kvServer) Range(ctx context.Context, r *pb.RangeRequest) (*pb.RangeResponse, error)
```

What this code does:

- validates the request
- forwards it to `s.kv.Range(ctx, r)`
- fills the response header

The subtle but important point is:

- `s.kv` is stored as the interface `etcdserver.RaftKV`
- the concrete value behind it is `*EtcdServer`

So this interface call ends up executing `(*EtcdServer).Range`.

## Step 3: The actual endpoint implementation

Now open:

- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go)

The important method is:

```go
func (s *EtcdServer) Range(ctx context.Context, r *pb.RangeRequest) (*pb.RangeResponse, error)
```

This is the real implementation of the read endpoint.

What this code is responsible for:

- request tracing
- deciding whether this is a serializable or linearizable read
- auth checks
- calling `txn.Range(...)`

For a serializable request, this branch is the most important:

- because `r.Serializable` is true, etcd does not call `linearizableReadNotify`
- the code goes directly toward auth and local read execution

This is the core simplification of the serializable path.

## Step 4: Serialized read execution

Still in [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go):

`EtcdServer.Range` calls into:

```go
txn.Range(ctx, s.Logger(), s.KV(), r)
```

That means the actual read logic is delegated to the `txn` package.

The `doSerialize(...)` helper around it is responsible for:

- extracting auth information
- checking permissions
- running the read closure
- checking auth revision staleness

Despite the method name, `doSerialize(...)` is not about the serializable consistency mode itself. It is mostly about running a serialized authenticated read path inside the server logic.

## Step 5: Range execution in the txn layer

Now open:

- [server/etcdserver/txn/range.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/txn/range.go)

This file is responsible for:

- opening the MVCC read transaction
- converting `RangeRequest` to `mvcc.RangeOptions`
- filtering and sorting results
- assembling the final `RangeResponse`

The most important steps are:

1. open a read transaction with `kv.Read(...)`
2. call `txnRead.Range(...)`
3. post-process the result
4. build the response object

This file is the bridge between API semantics and MVCC semantics.

In other words:

- `v3_server.go` decides how the request should be served
- `txn/range.go` decides how the response should be built from storage results

## Step 6: MVCC read transaction

Now open:

- [server/storage/mvcc/kv.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/kv.go)
- [server/storage/mvcc/kvstore_txn.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/kvstore_txn.go)

This layer is responsible for:

- opening MVCC read snapshots
- checking revision rules
- looking up revisioned keys in the in-memory index
- fetching serialized values from the backend

This is the heart of the actual data lookup.

The key functions are:

- `store.Read(...)`
- `storeTxnCommon.Range(...)`
- `rangeKeys(...)`

The mental model is:

1. snapshot the current revision
2. ask the in-memory MVCC index which revision pair matches `foo`
3. use that revision pair to load the serialized record from Bolt
4. unmarshal it into `mvccpb.KeyValue`

This explains an important etcd behavior:

etcd does not primarily read by scanning Bolt directly by logical key.

Instead, it:

- uses the in-memory revision index to resolve the logical key to a revisioned record
- then fetches that revisioned record from the backend

That is why MVCC revisions matter so much in etcd.

## Step 7: Response returns to the client

Once the MVCC result is assembled into `pb.RangeResponse`, the path reverses:

- `txn.Range` returns to `EtcdServer.Range`
- `EtcdServer.Range` returns to `kvServer.Range`
- gRPC sends the response back to the client
- the client unwraps it into `GetResponse`
- `etcdctl` prints the result

At that point the whole serializable read is complete.

## What Is Skipped In Serializable Flow

This section is here because this is where people usually get confused.

The serializable path does not use:

- `linearizableReadNotify`
- `linearizableReadLoop`
- raft `ReadIndex`
- waiting for local applied index to catch up with a confirmed raft read state

Those pieces belong to linearizable reads.

You can find them in:

- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go)
- [server/etcdserver/raft.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/raft.go)

That code is worth reading after you are comfortable with the simpler serializable flow.

## End-To-End One-Line Trace

If you want a short trace to keep in your head while reading code, use this:

`etcdctl get foo --consistency=s -> getCommandFunc -> client.Get -> OpGet/toRangeRequest -> gRPC Range -> kvServer.Range -> EtcdServer.Range -> txn.Range -> mvcc.Range -> response`

## File Map

This section is for navigation. When you forget where something lives, start here.

### CLI and client

- [etcdctl/ctlv3/command/get_command.go](/Users/nikitazigman/code/open_source/etcd/etcdctl/ctlv3/command/get_command.go)
  Responsible for the `etcdctl get` command, flags, and converting CLI arguments into client options.

- [etcdctl/ctlv3/command/global.go](/Users/nikitazigman/code/open_source/etcd/etcdctl/ctlv3/command/global.go)
  Responsible for building the client configuration and constructing `clientv3.Client`.

- [client/v3/client.go](/Users/nikitazigman/code/open_source/etcd/client/v3/client.go)
  Responsible for constructing the main client object, dialing gRPC, and wiring sub-clients like `KV`.

- [client/v3/kv.go](/Users/nikitazigman/code/open_source/etcd/client/v3/kv.go)
  Responsible for the client-side KV API, including `Get`.

- [client/v3/op.go](/Users/nikitazigman/code/open_source/etcd/client/v3/op.go)
  Responsible for request options and conversion from client operations to protobuf requests.

### Server startup and service registration

- [server/main.go](/Users/nikitazigman/code/open_source/etcd/server/main.go)
  Thin binary entrypoint.

- [server/etcdmain/etcd.go](/Users/nikitazigman/code/open_source/etcd/server/etcdmain/etcd.go)
  Real process startup path before the embedded server is constructed.

- [server/embed/etcd.go](/Users/nikitazigman/code/open_source/etcd/server/embed/etcd.go)
  Responsible for building `config.ServerConfig`, constructing `EtcdServer`, and starting peer/client serving.

- [server/embed/serve.go](/Users/nikitazigman/code/open_source/etcd/server/embed/serve.go)
  Responsible for creating the gRPC and HTTP serving stack around `EtcdServer`.

- [server/etcdserver/api/v3rpc/grpc.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/grpc.go)
  Responsible for registering gRPC services like KV, Watch, Lease, Cluster, Auth, and Maintenance.

### Server request handling

- [server/etcdserver/api/v3rpc/quota.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/quota.go)
  Responsible for quota-aware wrappers around gRPC services.

- [server/etcdserver/api/v3rpc/key.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/key.go)
  Responsible for the KV gRPC handler adapter, including `Range`.

- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go)
  Responsible for the actual v3 endpoint implementations such as `Range`, `Put`, and `Txn`.

- [server/etcdserver/txn/range.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/txn/range.go)
  Responsible for turning a `RangeRequest` into an MVCC read and building the `RangeResponse`.

### Storage and MVCC

- [server/storage/mvcc/kv.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/kv.go)
  Responsible for the MVCC interfaces and transaction abstractions.

- [server/storage/mvcc/kvstore_txn.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/kvstore_txn.go)
  Responsible for the concrete MVCC transaction read logic and backend fetch path.

### Linearizable read path for comparison

- [server/etcdserver/raft.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/raft.go)
  Responsible for the raft node event loop and delivery of `ReadState`.

- [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go)
  Also contains the linearizable read machinery such as `linearizableReadNotify` and `linearizableReadLoop`.

## Suggested Reading Order

If you want to study the serializable read path in code without getting lost, read in this order:

1. [etcdctl/ctlv3/command/get_command.go](/Users/nikitazigman/code/open_source/etcd/etcdctl/ctlv3/command/get_command.go)
2. [client/v3/kv.go](/Users/nikitazigman/code/open_source/etcd/client/v3/kv.go)
3. [client/v3/op.go](/Users/nikitazigman/code/open_source/etcd/client/v3/op.go)
4. [server/etcdserver/api/v3rpc/key.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/api/v3rpc/key.go)
5. [server/etcdserver/v3_server.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/v3_server.go)
6. [server/etcdserver/txn/range.go](/Users/nikitazigman/code/open_source/etcd/server/etcdserver/txn/range.go)
7. [server/storage/mvcc/kvstore_txn.go](/Users/nikitazigman/code/open_source/etcd/server/storage/mvcc/kvstore_txn.go)

If you finish this path and want to go one level deeper, the next best comparison is:

`serializable get` vs `linearizable get`

That comparison makes the role of raft in reads much easier to understand.
