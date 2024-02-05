# 개요

- 모든 노드에 대해 왼쪽과 오른쪽 서브트리의 높이 차이가 일정 범위 내에 있도록 유지하는 것을 의미
- 이는 트리의 탐색, 삽입, 삭제 연산의 최악의 시간 복잡도를 개선하기 위해 필요
- 균형 잡힌 트리는 트리의 높이를 최소한으로 유지하여 연산의 효율성을 보장

# AVL 트리

- 자동 균형을 맞추는 이진 탐색 트리로 모든 노드에 대해 왼쪽과 오른쪽 서브트리의 높이 차이가 최대 1이 됨
- 회전(rotation) 연산을 사용하여 트리의 균형을 유지
- 회전은 트리의 구조를 재배치하는 연산으로, LL, RR, LR, RL의 4가지 유형이 있음
- 노드 삽입이나 삭제 후에도 트리의 높이가 log(n)에 근접하도록 유지하며, 이를 통해 연산의 최악 시간 복잡도를 보장

# 예시로 AVL 트리를 사용한 이유

- 트리의 균형을 이해하는 데 있어서 가장 기본적이면서도 교육적인 예시이기 때문
- 특히, 회전(rotation)이라는 개념을 도입하여 트리의 구조를 재조정함으로써 균형을 맞추는 방식은 다른 균형 이진 트리 구현에도 영향을 미침

## AVL 트리의 회전

균형 이진 탐색 트리에서 노드의 높이 균형을 맞추기 위해 사용하는 네 가지 기본 회전 기법은 다음과 같음:

| 종류 | 사용 시점 | 사용 결과 |
|------|-----------|---------|
| LL   | 왼쪽 자식의 왼쪽 서브트리에 노드 삽입으로 불균형 발생 시 | 불균형이 발생한 노드를 기준으로 오른쪽으로 회전 |
| RR   | 오른쪽 자식의 오른쪽 서브트리에 노드 삽입으로 불균형 발생 시 | 불균형이 발생한 노드를 기준으로 왼쪽으로 회전 |
| LR   | 왼쪽 자식의 오른쪽 서브트리에 노드 삽입으로 불균형 발생 시 | 불균형이 발생한 노드의 왼쪽 자식을 기준으로 왼쪽 회전 후 불균형 노드를 오른쪽으로 회전 |
| RL   | 오른쪽 자식의 왼쪽 서브트리에 노드 삽입으로 불균형 발생 시 | 불균형이 발생한 노드의 오른쪽 자식을 기준으로 오른쪽 회전 후 불균형 노드를 왼쪽으로 회전 |

# 예제 코드

- C언어로 AVL 트리에 노드를 삽입하고 필요 시 회전을 수행하여 트리를 균형 잡히는 과정을 보여줌
- 실행 결과는 AVL 트리의 중위 순회 결과를 출력하여, 균형이 잘 맞춰진 트리 구조 확인

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int key;
    struct Node *left, *right;
    int height;
} Node;

// 노드의 높이를 반환하는 함수
int height(Node *N) {
    if (N == NULL)
        return 0;
    return N->height;
}

// 두 정수 중 최대값을 반환하는 함수
int max(int a, int b) {
    return (a > b)? a : b;
}

// 새 노드를 생성하는 함수
Node* newNode(int key) {
    Node* node = (Node*)malloc(sizeof(Node));
    node->key   = key;
    node->left   = NULL;
    node->right  = NULL;
    node->height = 1; // 새 노드는 항상 리프 노드로 추가
    return node;
}

// 오른쪽 회전 함수(RR 회전)
Node *rightRotate(Node *y) {
    Node *x = y->left;
    Node *T2 = x->right;

    // 회전 수행
    x->right = y;
    y->left = T2;

    // 높이 업데이트
    y->height = max(height(y->left), height(y->right))+1;
    x->height = max(height(x->left), height(x->right))+1;

    // 새 루트 반환
    return x;
}

// 왼쪽 회전 함수(LL 회전)
Node* leftRotate(Node* x) {
    Node* y = x->right;
    Node* T2 = y->left;

    // 회전 수행
    y->left = x;
    x->right = T2;

    // 높이 업데이트
    x->height = max(height(x->left), height(x->right)) + 1;
    y->height = max(height(y->left), height(y->right)) + 1;

    // 새로운 루트 반환
    return y;
}

// LR 회전 수행 함수
Node* LRrotate(Node* node) {
    // 먼저 왼쪽 자식 노드에 대해 LL 회전
    node->left = leftRotate(node->left);

    // 그 다음 불균형 노드에 대해 RR 회전
    return rightRotate(node);
}

// RL 회전 수행 함수
Node* RLrotate(Node* node) {
    // 먼저 오른쪽 자식 노드에 대해 RR 회전
    node->right = rightRotate(node->right);

    // 그 다음 불균형 노드에 대해 LL 회전
    return leftRotate(node);
}

// 이진 탐색 트리에 노드를 삽입하는 함수
// 이 함수는 노드를 삽입한 후, AVL 트리의 균형을 맞추기 위해 필요한 회전 수행
Node* insert(Node* node, int key) {
    /* 1. 이진 탐색 트리의 일반적인 삽입 연산 */
    if (node == NULL)
        return(newNode(key));

    if (key < node->key)
        node->left  = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);
    else // 동일한 키는 허용하지 않음
        return node;

    /* 2. 이 노드의 높이 업데이트 */
    node->height = 1 + max(height(node->left), height(node->right));

    /* 3. 이 노드의 균형도 확인 및 회전 수행 */
    int balance = height(node->left) - height(node->right);

    // LL Case
    if (balance > 1 && key < node->left->key)
        return rightRotate(node);

    // RR Case
    if (balance < -1 && key > node->right->key)
        return leftRotate(node);

    // LR Case
    if (balance > 1 && key > node->left->key) {
        node->left = leftRotate(node->left);
        return rightRotate(node);
    }

    // RL Case
    if (balance < -1 && key < node->right->key) {
        node->right = rightRotate(node->right);
        return leftRotate(node);
    }

    /* 반환된 노드가 새로운 루트가 됨 */
    return node;
}

// 트리의 중위 순회 함수
void inorder(Node *root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->key);
        inorder(root->right);
    }
}

// 주 함수
int main() {
    Node *root = NULL;

    // 트리 생성 및 노드 삽입
    root = insert(root, 10);
    root = insert(root, 20);
    root = insert(root, 30);
    root = insert(root, 40);
    root = insert(root, 50);
    root = insert(root, 25);

    printf("Inorder traversal of the constructed AVL tree is \n");
    inorder(root);

    return 0;
}
```

# AVL 트리와 Red-Black 트리의 차이

- 둘 다 균형 이진 탐색 트리(Balanced Binary Search Trees)의 일종으로, 탐색, 삽입, 삭제 연산을 효율적으로 수행하기 위해 트리의 균형을 유지
- 각각의 트리가 균형을 유지하는 방식과 사용하는 메커니즘에는 몇 가지 차이점이 있음
- 각각의 특성에 따른 장단점이 있어 상황에 따라 적합한 트리를 선택하는 것이 중요

## AVL 트리

높이를 기반으로 하는 엄격한 균형을 유지

- 노드의 높이(height)를 사용하여 균형 유지
- 트리의 모든 노드에서 왼쪽 자식과 오른쪽 자식의 높이 차이가 최대 1을 넘지 않도록 함
- 높이 차이가 2 이상이 되는 경우, LL, RR, LR, RL 회전을 통해 균형 재조정
- AVL 트리는 높이 균형을 매우 엄격하게 유지하기 때문에 삽입, 삭제 시 많은 회전이 필요할 수 있음
- `height` 정보가 필요하며, `color`는 사용하지 않음

## Red-Black 트리

색상을 기반으로 하는 덜 엄격한 균형을 유지

- 노드의 색깔(color)을 사용하여 균형 유지. 각 노드는 빨간색 또는 검은색
- 특정 규칙(레드-블랙 규칙)을 따름. 이 규칙은 트리의 균형을 대략적으로만 유지하며, AVL 트리보다 덜 엄격
- 레드-블랙 트리의 균형 조정은 색깔 변경과 회전을 통해 이루어짐
- 특정 조작 후에 규칙을 위반하는 경우(예: 빨간색 노드가 연속으로 나타나는 경우), 균형을 위한 조정이 수행
- `color` 정보가 필요하며, 노드의 `height`는 직접적으로 사용하지 않음