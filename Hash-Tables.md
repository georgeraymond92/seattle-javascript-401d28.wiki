# Hash Tables
A Hash Table is a data structure that utilizes key value pairs. Each "node" or "bucket" will have both a key and a value. That hash is the encoded key in the key value pair. The Hash will point directly to the location of the value so that data can always be retrieved in operations of O(1).
### Terms
###### Hash
A Hash is a string that has been converted into some sort of "hashed" value by an algorithm. This could be used to define the index in an array in the case of a Hash Table.
###### Buckets
A Bucket is what is contained at each individual index of a hash table. This could potentially be multiple key value pairs as the result of a collision.
###### Collisions
A collision When multiple values are 'hashed' to the same index in a hash table.