# basic bits to describe status
```
// 0 means a token is not found, 1 means a token is found
detected_bits:	0100 1111	// token-7,5,4 is fonud, token-6,3,2,1,0 is not found.
```
```
// 0 means a token is joined, 1 means a token is not joined  
last_group(10 ~ 14sec):	0111 1111 	// token-7 is joined, token-6,5,4,3,2,1,0 is not joined.
middle_group(5 ~ 9sec):	1100 1111 	// token-5,4 is joined, token-7,6,3,2,1,0 is not joined.
first_group(0 ~ 4sec):	1111 1111	// token-7,6,5,4,3,2,1,0 is not joined.
```
# basic idea of algorithm to change bits  
1. Apply an OR operation between each of basic bits(excluding detected_bits) and detected_bits and assign a result to each group to remove detected tokens from all group.  
```
// before
  detected_bits:1100 1111
  last_group:	0111 1111  
  middle_group:	1100 1111  
  first_group:	1111 1111
// after
  detected_bits:1100 1111
  last_group:	1111 1111  
  middle_group:	1100 1111  
  first_group:	1111 1111
```

2. Apply an XNOR operation between detected_bits and each of the basic bits (excluding detected_bits) and waiting_bits, assigning the result back to detected_bits after each operation. This removes duplicate tokens from detected_bits so that only newly detected tokens are added to last_group.
### CORE IDEA
We just apply some bit-operation between detected_bits and each of the basic bits (excluding detected_bits) to remove duplicate tokes from detected_bits.  
so now We write logical table of expexted result down here.
| detected_bits | one of basic bits(excluding detected_bits) | new detected_bits |
| :---: | :---: | :---: |
| 0 | 0 | 1 (duplicate token is removed) |
| 0 | 1 | 0 (new detected token is left) |
| 1 | 0 | don't care (because of process 1. of this algorithm) |
| 1 | 1 | 1 (duplicate token is removed) |

We found expected bit-operation is xnor-operation.  
```
// before
  detected_bits:0100 1110
  last_group:	1111 1111  
  middle_group:	1100 1111  
  first_group:	1111 1111
  waiting_bits:  1111 1110
// after
  detected_bits:0111 1111
  last_group:	1111 1111  
  middle_group:	1100 1111  
  first_group:	1111 1111
  waiting_bits:  1111 1110
```


3. Apply an And operation between detected_bits and last_group, assign the result to last_group to add new detected tokens to last_group.
```
// before
  detected_bits:0111 1110
  last_group:	1111 1111  
  middle_group:	1100 1111  
  first_group:	1111 1111
// after
  detected_bits:0111 1110
  last_group:	0111 1110  
  middle_group:	1100 1111  
  first_group:	1111 1111
```

## every one second
4. count all timer of a group down

5. if one of counter is 0 sec, send a group that has the counter to a server to notify begin of a game.

6. add sent bits of the group to waiting_bits by an And operation.
```
// before
  first_group:  0111 1111
  waiting_bits:  1111 1111
// after
  first_group(0sec):  0111 1111
  waiting_bits:  0111 1111  
```

7. shift basic bits and counter.  
```
basic bits: |   detected_bits |  last_group  |  middle_group  |   first_group |  
== shifted by length of detected_bits =>  
basic bits: |   detected_bits |   detected_bits |  last_group  |  middle_group  |  
```
```
counter: |   last_counter |   middle_counter |  first_counter  |  
== shifted by length of counter =>  
counter: |   last_counter |   last_counter |   middle_counter |  
```

8. Apply OR operation between not of detected_bits and waiting_bits to notify end of game to a server.
```
// before
  detected_bits:  1111 1111
  ~detected_bits:  0000 0000
  waiting_bits:  0111 1111
// after
  ~detected_bits | waiting_bits: 0111 1111 // 0 means a token should be notified.
```

9. Apply OR operation between ~detected_bits | waiting_bit and waiting_bits and assign a result of this operation to waiting_bits
```
// before
  detected_bits:  1111 1111
  ~detected_bits:  0000 0000
  waiting_bits:  0111 1111
  ~detected_bits | waiting_bits: 0111 1111 // 0 means a token should be notified.
// after
  waiting_bits:  0111 1111
  ~(~detected_bits | waiting_bits): 1000 0000 // 0 means a token should be notified.
  waiting_bits | ~(~detected_bits | waiting_bits): 1111 1111 // 0 means a token should be notified.

```
