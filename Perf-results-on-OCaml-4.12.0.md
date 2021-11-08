# Tezos Perf Results on OCaml 4.12.0

### Import a snapshot

```
rm -rf ~/.tezos-node
./tezos-node identity generate
./tezos-node config init --network granadanet
OCAMLRUNPARAM=v=0x400 /usr/bin/time ./tezos-node snapshot import ~/ocaml/snapshot/tezos-granadanet-642871.full
```

**Time**

```
194.94user 64.70system 4:10.38elapsed 103%CPU (0avgtext+0avgdata 1003888maxresident)k
0inputs+5489304outputs (0major+4627877minor)pagefaults 0swaps
```

**GC Stats**

```
allocated_words: 22526627098
minor_words: 21960679488
promoted_words: 426976315
major_words: 992923925
minor_collections: 83843
major_collections: 102
heap_words: 71561728
heap_chunks: 22
top_heap_words: 106775552
compactions: 3
forced_major_collections: 9
```

**Perf**

`perf stat ./tezos-node snapshot import ~/ocaml/snapshot/tezos-granadanet-642871.full`

```
Performance counter stats for './tezos-node snapshot import /home/sudha/ocaml/snapshot/tezos-granadanet-642871.full':

        275,105.66 msec task-clock                #    0.976 CPUs utilized          
         4,235,026      context-switches          #    0.015 M/sec                  
             8,266      cpu-migrations            #    0.030 K/sec                  
         7,025,395      page-faults               #    0.026 M/sec                  
   567,686,960,626      cycles                    #    2.064 GHz                    
   666,485,879,384      instructions              #    1.17  insn per cycle         
   113,577,910,628      branches                  #  412.852 M/sec                  
     1,419,251,349      branch-misses             #    1.25% of all branches        

     281.801671762 seconds time elapsed

     195.644448000 seconds user
      93.103344000 seconds sys
```

**Flamegraph:** https://gist.github.com/344a7dfaa9998837d32a160ab3bf5bb2

### Bootstrap - Normal mode

```
OCAMLRUNPARAM=v=0x400 /usr/bin/time ./tezos-node run --history-mode full --rpc-addr 127.0.0.1:8732 --connections 10
```

**Time**

```
544.71user 68.56system 12:49.91elapsed 79%CPU (0avgtext+0avgdata 1226076maxresident)k
0inputs+1843136outputs (0major+19853103minor)pagefaults 0swaps
```

**GC Stats**

```
allocated_words: 3693426640
minor_words: 3364627990
promoted_words: 181942837
major_words: 510741487
minor_collections: 12951
major_collections: 74
heap_words: 8583680
heap_chunks: 16
top_heap_words: 53271552
compactions: 1
forced_major_collections: 6
```

**perf stat**

`perf stat -p 3996399` -- this is the child process of block validator

```
Performance counter stats for process id '3996399':

        425,974.86 msec task-clock                #    0.790 CPUs utilized          
            26,130      context-switches          #    0.061 K/sec                  
             2,712      cpu-migrations            #    0.006 K/sec                  
         7,171,538      page-faults               #    0.017 M/sec                  
   931,978,762,596      cycles                    #    2.188 GHz                    
 1,759,423,938,133      instructions              #    1.89  insn per cycle         
   207,433,930,074      branches                  #  486.963 M/sec                  
     2,871,452,978      branch-misses             #    1.38% of all branches        

     539.075427213 seconds time elapsed
```

**Flamegraph:** https://gist.github.com/Sudha247/aac16a20db97696de75b371f89934672

### Reconstruct

This is a long running process.

### Reconstruct

```
OCAMLRUNPARAM=v=0x400 /usr/bin/time ./tezos-node reconstruct &> ../reconstruct-out-stock.txt
```
**Time**

```
20170.07user 3513.38system 6:43:14elapsed 97%CPU (0avgtext+0avgdata 2901232maxresident)k
3221272inputs+246219528outputs (2major+20721367minor)pagefaults 0swaps
```

**GC stats**

```
allocated_words: 3305323217841
minor_words: 3299585952333
promoted_words: 144744591510
major_words: 150481857018
minor_collections: 12590965
major_collections: 5952
heap_words: 131671040
heap_chunks: 20
top_heap_words: 347896320
compactions: 73
forced_major_collections: 323
```

**Flamegraph:** https://gist.github.com/Sudha247/862514f2ec6c77288592ddd4100396ad
