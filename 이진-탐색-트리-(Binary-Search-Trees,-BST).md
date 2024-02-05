# 개요

- 노드들이 특정 순서를 따라 배열된 이진 트리
- 데이터의 삽입, 삭제, 탐색과 같은 연산을 효율적으로 수행

# 특성

- 각 노드는 유일한 키를 가짐
- 노드의 왼쪽 서브 트리에 있는 모든 노드의 키는 해당 노드의 키보다 작음
- 노드의 오른쪽 서브 트리에 있는 모든 노드의 키는 해당 노드의 키보다 큼
- 왼쪽과 오른쪽 서브 트리도 이진 탐색 트리

# 예시 모양

```
          10
      /         \
     5          15
   /  \        /  \
  3    7     13   18
 / \  / \    / \  / \
1  4  6  8  11 14 16 19
 \        \  \     \  \
  2        9  12    17 20
```

# 예시 코드

```c
#include <stdio.h>
#include <stdlib.h>

// 이진 탐색 트리의 노드 구조를 정의하는 구조체
typedef struct node {
    int key;                // 노드에 저장된 값
    struct node *left;      // 왼쪽 자식 노드를 가리키는 포인터
    struct node *right;     // 오른쪽 자식 노드를 가리키는 포인터
} Node;

// 새로운 노드를 생성하는 함수
Node* newNode(int item) {
    Node* temp = (Node*)malloc(sizeof(Node)); // 새 노드에 메모리 할당
    temp->key = item;                         // 노드에 값 저장
    temp->left = temp->right = NULL;          // 자식 노드 포인터를 NULL로 초기화
    return temp;                              // 새로 생성된 노드 반환
}

// 이진 탐색 트리에 새로운 노드를 삽입하는 함수
Node* insert(Node* node, int key) {
    // 현재 노드가 NULL이라면 새 노드를 생성해서 반환
    if (node == NULL) return newNode(key);

    // 삽입하려는 키가 현재 노드의 키보다 작으면 왼쪽 서브트리에 삽입
    if (key < node->key)
        node->left = insert(node->left, key);
    // 삽입하려는 키가 현재 노드의 키보다 크면 오른쪽 서브트리에 삽입
    else if (key > node->key)
        node->right = insert(node->right, key);

    return node; // 변경된 루트 노드 반환
}

// 이진 탐색 트리를 중위 순회하며 노드의 값을 출력하는 함수
void inorder(Node* root) {
    if (root != NULL) {
        inorder(root->left);         // 왼쪽 서브트리 순회
        printf("%d ", root->key);  // 현재 노드의 값을 출력
        inorder(root->right);        // 오른쪽 서브트리 순회
    }
}

// 메인 함수: 이진 탐색 트리를 생성하고 중위 순회로 출력
int main() {
    Node* root = NULL; // 트리의 루트 노드 초기화
    // 삽입할 키들의 목록
    int keys[] = {10, 5, 15, 3, 7, 13, 18, 1, 4, 6, 8, 11, 14, 16, 19, 2, 9, 12, 17, 20};

    // 배열에 있는 모든 키를 트리에 삽입
    for (int i = 0; i < 20; i++) {
        root = insert(root, keys[i]);
    }

    printf("Inorder Traversal: ");
    inorder(root); // 중위 순회를 통해 트리의 모든 노드 출력

    return 0;
}
```

# 출력 결과

```
Inorder Traversal: 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20
```

# 해설

- `insert` 함수는 주어진 키를 트리에 적절한 위치에 삽입
- 키가 현재 노드보다 작으면 왼쪽 자식으로, 크면 오른쪽 자식으로 이동하여 재귀적으로 삽입 위치를 찾음
- `inorder` 함수는 트리를 중위 순회하며 모든 노드의 키를 오름차순으로 출력
- 이 방식으로 데이터를 정렬된 순서로 관리