# 개요

- 노드 기반의 이진 트리 구조로, 각 노드에는 키(key)와 관련 데이터가 저장
- BST의 기본 원칙은 모든 노드는 유일한 키를 가지며, 각 노드의 왼쪽 서브트리에는 해당 노드의 키보다 작은 모든 키를, 오른쪽 서브트리에는 해당 노드의 키보다 큰 모든 키를 저장
- 이 속성 덕분에 BST에서 데이터의 삽입, 검색, 삭제 연산을 효율적으로 수행 가능

# 특징

- **정렬된 순회**: 중위 순회를 통해 트리에 저장된 모든 키를 정렬된 순서로 방문 가능
- **탐색 연산**: O(log n) 시간 복잡도에서의 빠른 탐색, 삽입, 삭제 지원 (단, 트리가 균형 잡혀 있어야 함)
- **동적 집합 연산 지원**: 최소값 찾기, 최대값 찾기, 후속자 찾기, 전임자 찾기 등의 동적 집합 연산 지원

# Python 예시 코드

- 아래는 BST에 데이터를 삽입하고 중위 순회를 통해 데이터를 정렬된 순서로 출력하는 Python 코드
- 이 코드는 BST의 기본적인 구현과 사용 방법을 보여줌

```python
class Node:
    def __init__(self, key):
        self.left = None
        self.right = None
        self.val = key

# BST에 노드를 삽입하는 함수
def insert(root, key):
    if root is None:
        return Node(key)
    else:
        if root.val < key:
            root.right = insert(root.right, key)
        else:
            root.left = insert(root.left, key)
    return root

# 중위 순회를 통해 트리의 노드를 정렬된 순서로 출력하는 함수
def inorder_traversal(root):
    if root:
        inorder_traversal(root.left)
        print(root.val, end=' ')
        inorder_traversal(root.right)

# BST 생성 및 노드 삽입 예제
root = None
keys = [20, 8, 22, 4, 12, 10, 14]
for key in keys:
    root = insert(root, key)

# 정렬된 순서로 노드 출력
print("Inorder traversal of the given tree:")
inorder_traversal(root)
```

# 출력 결과

```
Inorder traversal of the given tree:
4 8 10 12 14 20 22
```

- 이 코드는 BST의 기본 구조를 정의하고, 새로운 노드를 삽입하는 기능과 트리를 중위 순회하면서 노드 값을 출력
- 중위 순회를 통해 트리에 저장된 데이터를 오름차순으로 정렬하여 출력