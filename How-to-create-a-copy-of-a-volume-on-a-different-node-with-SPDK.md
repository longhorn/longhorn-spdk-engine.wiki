# Summary
In this wiki we will describe how to create a copy of a volume on a different node where another instance of SPDK is running. Actually we can perform the copy operation of the live data only if the volume is stopped, but in near future this procedure will be part of an enhanced procedure that will be able to copy the volume meanwhile the owner is writing over it.

# Terminology
Even if in SPDK both live data and snapshots are lvols (with the only difference that a snapshots is a read only lvol), in this page for simplicity we will refer only to the live data as lvol.

# Introduction
A longhorn volume is made of a stack of different SPDK logical volumes: the live data and all its snapshots. So, to create a new copy of the volume over a different node, we have to recreate all the layer of the stack and to link them together.

Copying all the volumes a node must contain, it will be possible to rebuild a new node with all the data it will have to manage.

# Nodes setup
Suppose we have a node, called `node1`, where an instance of `spdk_tgt` is running: here we have a logical volume store called `lvstore1` and a volume called `lvol1` which have 2 snapshots, called `snapshot1_1` and `snapshot1_2`. `snapshot1_2` is the older one, so it is at the bottom of the stack, above it we have `snapshot1_1` and at the top we found `lvol1`.
At this point, we create a new node called `node2` and what we want to do is to create a copy of `lvol1`, `snapshot1_2` and `snapshot1_2` in `node2`.

## App start on destination node
First of all we have to start SPDK app over `node2` with the command
```
./build/bin/spdk_tgt --json disk.json
```
where `disk.json` has this content:

```
{
    "subsystems": [
        {
            "subsystem": "bdev",
            "config": [
                {
                    "method": "bdev_aio_create",
                    "params": {
                        "block_size": 4096,
                        "name":"Aio2",
                        "filename": "/dev/sdc"
                    }
                }
            ]
        }
    ]
}
```
`/dev/sdc` in this example is the path to the block device of the physical disk.

One important thing to pay attention to is the `block_size` parameter, that is the block size of the bdev upon which will be created the lvol store: the block size of `node1` aio bdev must be equal or a multiple of the block size of `node2` aio bdev. This constraint has been put in the shallow copy operation we will see afterward to ensure better performances.

## Volume creation on destination node
On `node2` we have to create a new logical volume store called `lvstore2` with the JSON-RPC
```
bdev_lvol_create_lvstore Aio2 lvstore2
```
and upon it a new lvol called `lvol2`
```
bdev_lvol_create -l lvstore2 -t lvol2 10
```
Here we must pay attention to the size of `lvol2`, that must be equal to or greater than the size of the source lvol `lvol1`

## Volume export from destination node
In `node2` we have to create the transport for the fabric, in this case TCP
```
nvmf_create_transport -t tcp
```
then we create a nvmf subsystem
```
nvmf_create_subsystem nqn.2023-02.io.spdk:cnode2 -a -s SPDK00000000000002 -d SPDK_Controller
```
and we attach a namespace to this subsystem with
```
nvmf_subsystem_add_ns nqn.2023-02.io.spdk:cnode2 lvstore2/lvol2
```
To complete the operation we create a listener for this subsystem
```
nvmf_subsystem_add_listener nqn.2023-02.io.spdk:cnode2 -t tcp -a <node2_ipaddr> -s 4420
```

## Volume import into source node
In `node1` we have to attach to the exported `lvol2`
```
bdev_nvme_attach_controller -b `nvme1` -t tcp -a <node2_ipaddr> -n nqn.2023-02.io.spdk:cnode2 -s 4420 -f ipv4
```

## Data copy
We have to recreate the entire snapshot stack of `lvol1`, and this has to be done layer by layer. To copy the data, we perform a shallow copy operation, which copy only the cluster allocated to the logical volume. For example, if from `snapshot1_1` we read data belonging to a cluster not allocated, data will be read from the parent of this volume, i.e. `snapshot1_2`. So, if we want to create a copy of a snapshot, we have to copy only the cluster allocated to that snapshot and this can be done with the shallow copy.
We start in `node1` copying `snapshot1_2` over `nvme1`
```
bdev_lvol_shallow_copy lvstore1/snapshot1_2 nvme1
```
and then in `node2` we perform a snapshot of `lvol2`
```
bdev_lvol_snapshot lvstore2/lvol2 snapshot2_2
```
Now we reply the same operation for the layer above, so in `node1`
```
bdev_lvol_shallow_copy lvstore1/snapshot1_1 nvme1
```
and in `node2`
```
bdev_lvol_snapshot lvstore2/lvol2 snapshot2_1
```
Finally we copy the live data
```
bdev_lvol_shallow_copy lvstore1/lvol1 nvme1
```
It is important to stop the volume during this last operation (because actually we can't add a bdev in write only mode to a raid1 bdev).

At this point we have that lvol2-snapshot2_1-snapshot2_2 is a copy of lvol1-snapshot1_1-snapshot1_2, i.e each layer contain the same data of the corresponding one.

