# introduction
The Bet game is based on smart contract of TRON network. it can only use VOTEIT to bet. to simplify the logic, we currently support only a few modes.
# what to bet?
Block ID (block hash) of every block.like:"blockID":"0000000001a6b073cab4f0fe90d687c50dfeab80e56d889480c0071c351f4ba3". all bet modes are based on the last 5 characters of Block ID, we name it as L5BID for easy description.
## Support modes
1. ODD  means L5BID is ending with ODD character:(1,3,5,7,9,b,d,f)
2. EVEN  means L5BID is ending with ODD character:(0,2,4,6,8,a,c,e)
3. TWIN-D means L5BID is ending with Two identical contiguous characters.(eg:aa,11,00,33)
4. TRI-D means L5BID is ending with three identical contiguous characters.(eg:bbb,aaa,000,666)
5. QUA-D means L5BID is ending with four identical contiguous characters.(eg:bbbb,aaaa,2222,3333)
6. FIVE-D means L5BID is five identical contiguous characters.(eg:eeeee,aaaaa,22222,33333)
## Probability
we assume L5BID is random completely.
1. ODD: 1/2
2. EVEN: 1/2
3. TWIN-D: 1/16
4. TRI-D: 1/256
5. QUA-D: 1/4096
6. FIVE-D: 1/65536

