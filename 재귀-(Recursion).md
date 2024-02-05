# 개요

- 함수가 자기 자신을 호출하는 프로그래밍 기법
- 균형 이진 트리에서 재귀는 트리의 노드를 삽입, 삭제, 탐색하는 과정에서 자주 사용

# Red-Black Tree에서 재귀의 사용 예

- **노드 삽입과 균형 재조정:** 새로운 노드를 삽입한 후 Red-Black Tree의 특성을 유지하기 위해 균형을 재조정할 필요가 있을 때, 재귀를 사용하여 부모 노드와 조상 노드를 따라 올라가며 필요한 회전과 색 변경을 수행할 수 있음
- **노드 삭제와 균형 재조정:** 노드를 삭제한 후에도 트리의 균형을 재조정해야 할 경우, 삭제된 노드의 자리를 차지할 노드를 찾고, 필요한 회전과 색 변경을 재귀적으로 수행

# 예시 코드

- 아래 C언어 예시 코드는 Red-Black Tree의 노드 삽입 중 재귀적 구현을 간략하게 표시
- 실제 Red-Black Tree 구현에서는 삽입 후 균형을 맞추기 위한 추가적인 로직이 필요하지만, 여기서는 삽입 과정에 초점을 맞춤

```c
#include <stdio.h>
#include <stdlib.h>

typedef enum { RED, BLACK } color_t;

typedef struct node_t {
    int data;
    color_t color;
    struct node_t *left, *right, *parent;
} node_t;

node_t* createNode(int data) {
    node_t* newNode = (node_t*)malloc(sizeof(node_t));
    newNode->data = data;
    newNode->color = RED;
    newNode->left = newNode->right = newNode->parent = NULL;
    return newNode;
}

// 이 함수는 재귀적으로 삽입 후 균형을 맞추는 로직을 포함
void fixViolation(node_t** root, node_t* newNode) {
    // 이 부분에서 새 노드의 부모 노드와 조부모 노드를 기반으로 균형을 맞추는 로직을 구현
    // 실제 구현은 복잡하므로 여기서는 간략하게만 다룸
    // 새 노드, 부모 노드, 조부모 노드의 색과 위치를 확인하고, 필요에 따라 회전과 색 변경 수행
}

node_t* insertRecursively(node_t* node, node_t* newNode, node_t** root) {
    if (node == NULL) return newNode;

    if (newNode->data < node->data) {
        node->left = insertRecursively(node->left, newNode, root);
        node->left->parent = node;
    } else if (newNode->data > node->data) {
        node->right = insertRecursively(node->right, newNode, root);
        node->right->parent = node;
    }

    // 삽입 후 균형 맞추기
    fixViolation(root, newNode);

    return node;
}

void inorderTraversal(node_t* root) {
    if (root != NULL) {
        inorderTraversal(root->left);
        printf("%d ", root->data);
        inorderTraversal(root->right);
    }
}

int main() {
    node_t* root = NULL;
    int data[] = {10, 20, 30, 40, 50, 25};  // 삽입할 데이터

    for (int i = 0; i < sizeof(data) / sizeof(data[0]); i++) {
        node_t* newNode = createNode(data[i]);
        if (root == NULL) {
            root = newNode;
            root->color = BLACK;  // 루트는 항상 Black
        } else {
            insertRecursively(root, newNode, &root);
        }
    }

    printf("Inorder traversal of the created tree:\n");
    inorderTraversal(root);
    printf("\n");

    return 0;
}
```

# 해설

- `insertRecursively` 함수는 재귀적으로 트리를 탐색하여 새 노드를 적절한 위치에 삽입
- 실제 Red-Black Tree에서는 이 과정 후에 노드의 색을 조정하고, 필요한 경우 트리를 회전하여 트리의 균형 유지
- 이러한 재귀적 접근 방식은 트리 구조를 탐색하고 수정하는 복잡한 로직을 보다 간결하고 이해하기 쉽게 만들어 줌

예시 코드에서 사용된 재귀적 성질은 두 가지 주요 부분을 볼 수 있음

## 노드 삽입

- `insertRecursively` 함수에서 새 노드를 적절한 위치에 삽입하는 과정은 재귀적
- 삽입하려는 노드의 데이터 값을 기준으로 현재 노드의 데이터 값과 비교하여 왼쪽 서브 트리 또는 오른쪽 서브 트리로 이동
- 이 과정은 삽입하려는 위치를 찾을 때까지 (즉, 현재 노드가 NULL이 될 때까지) 반복
- 각 단계에서 현재 노드를 기준으로 왼쪽 또는 오른쪽으로 분기하여 재귀적으로 함수를 호출하며, 적절한 위치에 도달하면 새 노드를 생성하여 트리에 연결

## 균형 맞추기

- 새 노드 삽입 후 Red-Black Tree의 속성을 유지하기 위해 필요한 균형 조정 로직인 `fixViolation` 함수 역시 재귀적 성질을 사용할 수 있음
- 이 함수에서는 삽입된 노드의 색과 그 부모, 조부모 노드의 색을 확인하고, 필요한 경우 회전과 색 변경을 수행하여 트리의 균형을 맞춤. 이 과정에서 특정 조건(예: 더블 레드 문제)에 따라 상위 노드로 이동하며 문제를 해결하기 위해 재귀적으로 함수를 호출할 수 있음
- 예를 들어, 회전 후에도 특정 조건이 만족되지 않는 경우, 트리의 상위 노드로 이동하여 추가적인 조정을 계속할 수 있음

- 재귀적 접근 방식은 트리 구조의 문제를 해결할 때 자주 사용
- 트리는 자연스럽게 재귀적인 구조를 가지기 때문에, 노드 삽입, 삭제, 탐색과 같은 연산을 재귀적으로 정의하고 구현하는 것이 직관적이고 효율적일 수 있음
- Red-Black Tree의 경우, 이러한 재귀적 방식을 통해 트리의 균형을 효과적으로 유지하고, 연산의 시간 복잡도를 보장