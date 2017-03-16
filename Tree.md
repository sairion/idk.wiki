### [Trees](https://en.wikipedia.org/wiki/Tree_(data_structure))

- [Binary Search Tree](https://en.wikipedia.org/wiki/Splay_tree)
- [Splay Tree](https://en.wikipedia.org/wiki/Splay_tree)
- [Suffix Tree](https://en.wikipedia.org/wiki/Suffix_tree)
    - 검색을 위한 트리
- [Treap](https://en.wikipedia.org/wiki/Treap)
- [AVL Tree](https://en.wikipedia.org/wiki/AVL_tree)
- [Red-Black Tree](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)
- B-Tree
    - Oftenly used in implementation of file systems
    - B+, 2-3-4 Tree
- [Trie](https://en.wikipedia.org/wiki/Trie)
    - "Unlike a binary search tree, no node in the tree stores the key associated with that node; instead, its position in the tree defines the key with which it is associated."
    - "All the descendants of a node have a common prefix of the string associated with that node, and the root is associated with the empty string. Values are not necessarily associated with every node. Rather, values tend only to be associated with leaves, and with some inner nodes that correspond to keys of interest."
- Finger Tree
    - Purely functional DS
- Threaded Binary Tree
    - http://yeop9657.blog.me/220830701320
    - Inorder traversal을 더 저렴한 비용으로 하기 위해 successor/predecessor의 포인터를 가지고 있는 트리...인듯?
    - 특징은 왼쪽 자식이 자식이 없을 경우 predecessor로 오른쪽 자식이 자식이 없을 경우 successor로...?

### Binary Search Tree
- operation의 복잡도: 대체로 height에 종속 즉 O(h) -> search, max, min, insert, delete

#### Balanced Binary Search Tree
- Skewed tree를 방지하기 위한 self-balancing 기법들을 가지고 있는 트리들이다. 이렇게 해 주는 이유는 skewed tree일 경우 사실상 insertion, search 등이 선형 operation(O(n))이 되어, List 대비 장점이 없어지기 때문임.

##### RB Tree
- AVL Tree와 비슷하게 self-balancing BST 이지만 RB Tree property가 다르다.
- AVL Tree에 비해서 strict하게 balance되어 있지는 않다. -> insertion/deletion에 더 용이하고, search에는 더 취약하다. (출처: http://www.geeksforgeeks.org/red-black-tree-set-1-introduction-2/)
- tree의 height를 O(lgN)로 강제하므로 대체로 O(h)인 tree의 오퍼레이션의 속도를 줄일 수 있다
- RB Tree property
    - 왼쪽, 오른쪽이 무조건 존재 (노드가 없으면 `NIL` = B 노드 )
    - Root는 블랙
    - `R` - `R` 이 불가능. `B` - `B` 는 가능 (= R의 자식노드들은 모두 `B`)
    - leaf node는 무조건 `R`
    - 어떤 노드로부터 시작되어 리프 노드에 도달하는 모든 경로에는 리프 노드를 제외하면 모두 같은 개수의 블랙 노드가 있다. (http://coducu.tistory.com/4)
- RB Tree operation
    - recolor()
    - rotate()
        - rotate left (r->l)
        - rotate right (l->r)