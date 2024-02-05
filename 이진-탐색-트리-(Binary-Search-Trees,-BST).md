# 개요

- 노드들이 특정 순서를 따라 배열된 이진 트리
- 데이터의 삽입, 삭제, 탐색과 같은 연산을 효율적으로 수행

# 특성

- 각 노드는 유일한 키를 가짐
- 노드의 왼쪽 서브 트리에 있는 모든 노드의 키는 해당 노드의 키보다 작음
- 노드의 오른쪽 서브 트리에 있는 모든 노드의 키는 해당 노드의 키보다 큼
- 왼쪽과 오른쪽 서브 트리도 이진 탐색 트리

# 예시 코드

```c
#include <stdio.h>
#include <stdlib.h>

// 이진 탐색 트리의 노드 구조체 정의
struct Node {
    int key;
    struct Node *left, *right;
};

// 새 노드를 생성하는 함수
struct Node* newNode(int item) {
    struct Node* temp = (struct Node*)malloc(sizeof(struct Node));
    temp->key = item;
    temp->left = temp->right = NULL;
    return temp;
}

// 이진 탐색 트리에 노드를 삽입하는 함수
struct Node* insert(struct Node* node, int key) {
    // 트리가 비어있는 경우 새 노드를 반환
    if (node == NULL) return newNode(key);

    // 그렇지 않으면 재귀적으로 트리를 내려감
    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);

    // 변경된 루트 포인터를 반환
    return node;
}

// 이진 탐색 트리를 중위 순회하는 함수
void inorder(struct Node* root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d \n", root->key);
        inorder(root->right);
    }
}

// 메인 함수
int main() {
    struct Node* root = NULL;
    root = insert(root, 50);
    insert(root, 30);
    insert(root, 20);
    insert(root, 40);
    insert(root, 70);
    insert(root, 60);
    insert(root, 80);

    // 중위 순회 출력
    printf("중위 순회: \n");
    inorder(root);

    return 0;
}
```

# 출력 결과

```
중위 순회: 
20 
30 
40 
50 
60 
70 
80 
```

# 해설

- `insert` 함수는 주어진 키를 트리에 적절한 위치에 삽입
- 키가 현재 노드보다 작으면 왼쪽 자식으로, 크면 오른쪽 자식으로 이동하여 재귀적으로 삽입 위치를 찾음
- `inorder` 함수는 트리를 중위 순회하며 모든 노드의 키를 오름차순으로 출력
- 이 방식으로 데이터를 정렬된 순서로 관리