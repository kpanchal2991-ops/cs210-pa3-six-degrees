1. The [] trap

If it used index[name] and the name wasnt there, it would add the name to the map. It would probably give it 0, so it would think the person was vertex 0. That means it could treat Zed like Ava and also mess up the index.

2. Two shortest paths

Kai and Nia can have two shortest paths. My program prints the one BFS finds first. Since addEdge puts new neighbors at the front, the neighbor order is based on that. BFS doesnt change the parent once it already found the person.

3. BFS or DFS

BFS is better because it checks the closest people first, so the first path is the shortest. DFS could go down a really long path before finding a shorter one. Like A could connect to C through B, but DFS might go through a bunch of other people first.

4. Big O

Degrees of separation is O(V + E) because BFS goes through the vertices and edges. Loading is O(P + F) usually because hash table lookup is usually constant time. If all the names go into one bucket, lookup is slower and it could be O(PF).

5. Double pointers

adj is similar to choices in PA2 because they are both arrays of pointers made with new. Each spot points to something else. adj has a spot for each possible person, and the actual friendships are stored in the linked list. It doesnt need one spot for every friendship.

6. My network

My network is a fantasy guild with 17 people. I made one big group and added some extra friendships. Aria has Elio as a suggestion with two mutual friends. Aria and Quin are 12 degrees apart. The shortcuts made some paths shorter than I expected.

Hash Report

I also did the hash report. The sample had 17 names, 29 buckets, and load factor 0.586207. My network had the same number of names and buckets because it also has 17 people. After adding 12 more people it changed to 59 buckets and the load factor was 0.491525.

This is rehashing. It makes more buckets when the old table gets too full and moves the names into the new buckets.