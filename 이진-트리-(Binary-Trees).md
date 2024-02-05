# 개요

- 각 노드가 최대 두 개의 자식 노드를 가질 수 있는 트리 구조
- 각 노드는 데이터 필드와 두 개의 자식 노드 포인터(왼쪽 자식과 오른쪽 자식)로 구성
- 데이터의 검색, 삽입, 삭제 등의 연산을 효율적으로 수행할 수 있게 해줌

# 특성

- **루트 노드**: 트리의 최상단에 있는 노드
- **부모 노드와 자식 노드**: 각 노드는 최대 두 개의 자식 노드(왼쪽 및 오른쪽)를 가지며, 각 자식 노드는 하나의 부모 노드를 가짐
- **리프 노드**: 자식이 없는 노드
- **서브트리**: 어떤 노드를 루트로 하는 모든 노드의 집합

# 예시 코드

- C언어로 작성된 아래 예시는 이진 트리의 기본적인 구조에 노드를 추가하는 기능을 포함

```c
#include <stdio.h>
#include <stdlib.h>

// 이진 트리 노드 구조체 정의
struct Node {
    int data;
    struct Node *left;
    struct Node *right;
};

// 새 노드 생성 함수
struct Node* createNode(int data) {
    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

// 이진 트리에 노드를 삽입하는 함수
struct Node* insertNode(struct Node *node, int data) {
    // 현재 노드가 NULL이라면 새 노드를 여기에 할당
    if (node == NULL) return createNode(data);

    // 삽입할 데이터가 현재 노드의 데이터보다 작으면 왼쪽에, 크면 오른쪽에 삽입
    if (data < node->data)
        node->left = insertNode(node->left, data);
    else if (data > node->data)
        node->right = insertNode(node->right, data);

    // 변경된 루트 포인터 반환
    return node;
}

// 이진 트리를 중위 순회하며 출력하는 함수
void inorderTraversal(struct Node *root) {
    if (root != NULL) {
        inorderTraversal(root->left);
        printf("%d ", root->data);
        inorderTraversal(root->right);
    }
}

// 메인 함수
int main() {
    struct Node *root = NULL;
    root = insertNode(root, 5);
    root = insertNode(root, 3);
    root = insertNode(root, 7);
    root = insertNode(root, 2);
    root = insertNode(root, 4);
    root = insertNode(root, 6);
    root = insertNode(root, 8);

    printf("중위 순회 결과: ");
    inorderTraversal(root);

    return 0;
}
```

# 출력 결과
```
중위 순회 결과: 2 3 4 5 6 7 8 
```

# 코드 분석

- 이진 트리를 구성하는 기본적인 노드의 생성, 삽입, 그리고 중위 순회(Inorder Traversal) 방식으로 트리를 순회하며 노드의 데이터를 출력
- 중위 순회는 왼쪽 서브 트리를 방문한 다음, 현재 노드를 처리하고 오른쪽 서브 트리를 방문하는 순서로 진행
- 이 순회 방식은 이진 탐색 트리에서 데이터를 오름차순으로 출력할 때 자주 사용

# 문제점

- 아래 문제점들은 트리의 성능과 효율성에 영향을 줄 수 있음
- 이 때문에 여러 가지 종류의 균형 이진 탐색 트리가 개발되게 됨

## 1. 불균형 트리의 성능 저하

- **균형 잡히지 않은 트리**: 이진 탐색 트리에서 데이터가 순서대로 삽입되는 경우(예: 오름차순 또는 내림차순으로 삽입) 트리가 한쪽으로 치우쳐 균형이 맞지 않게 될 수 있음. 이 경우, 트리의 높이가 최악의 경우 \(N\)에 가까워질 수 있으며(여기서 \(N\)은 노드의 수), 탐색, 삽입, 삭제 연산의 시간 복잡도가 \(O(N)\)으로 증가하여 성능이 저하

## 2. 재균형이 필요

- **재균형 비용**: 불균형을 해결하기 위해 AVL 트리나 Red-Black 트리와 같은 균형 이진 탐색 트리를 사용할 수 있음. 하지만, 이러한 트리들은 노드 삽입이나 삭제 시 트리의 균형을 유지하기 위한 추가적인 연산(회전 등)이 필요. 이러한 연산은 트리의 크기가 커질수록 비용이 증가

## 3. 최적의 트리 구성의 어려움

- **동적 변경에 따른 최적 구성**: 실시간으로 데이터가 변경되는 동적 환경에서 최적의 트리 구조를 유지하는 것은 어려울 수 있음. 데이터의 삽입과 삭제가 빈번하게 발생하면 트리의 균형을 지속적으로 유지하기 위한 추가 작업이 필요하며, 이는 성능 저하로 이어질 수 있음

## 4. 공간 복잡도

- **메모리 사용량**: 이진 트리의 각 노드는 데이터 외에도 두 개의 포인터(왼쪽 자식과 오른쪽 자식)를 유지해야 함. 이는 추가적인 메모리 사용을 의미하며, 특히 트리의 크기가 큰 경우 이러한 메모리 사용은 고려해야 할 요소가 됨