# 개요

- 이진 트리는 컴퓨터 과학에서 데이터를 저장하고 조직화하는 방법 중 하나
- 각 노드가 최대 두 개의 자식 노드를 가질 수 있는 트리 기반의 자료구조
- 각 노드는 일반적으로 데이터 요소와 두 개의 참조(왼쪽 자식과 오른쪽 자식을 가리키는 포인터)를 포함

# 특징

- **루트 노드:** 트리의 최상위에 위치한 노드
- **부모 노드와 자식 노드:** 트리에서 노드 A가 노드 B를 가리킬 때, A는 B의 부모 노드이며, B는 A의 자식 노드
- **서브트리:** 각 노드는 두 개의 서브트리를 가질 수 있으며, 이는 왼쪽과 오른쪽 자식 노드로부터 파생
- **리프 노드:** 자식이 없는 노드

# 예시 코드

- 아래는 간단한 이진 트리 구조와 기본적인 이진 트리의 순회 방법(중위 순회)을 보여주는 예시 코드
- 이진 트리를 생성하고, 중위 순회를 통해 트리의 모든 노드를 방문하는 함수가 포함

```python
class Node:
    """이진 트리의 노드를 나타내는 클래스"""
    def __init__(self, data):
        self.left = None  # 왼쪽 자식 노드
        self.right = None  # 오른쪽 자식 노드
        self.data = data  # 노드에 저장된 데이터

def inorder_traversal(root):
    """중위 순회 함수"""
    if root:
        # 왼쪽 서브트리를 순회
        inorder_traversal(root.left)
        # 현재 노드의 데이터를 출력
        print(root.data, end=' ')
        # 오른쪽 서브트리를 순회
        inorder_traversal(root.right)

# 이진 트리 생성
#       1
#     /   \
#    2     3
#   / \   / \
#  4   5 None None
# / \
#None None

root = Node(1)
root.left = Node(2)
root.right = Node(3)
root.left.left = Node(4)
root.left.right = Node(5)

# 이진 트리의 중위 순회
print("이진 트리의 중위 순회 결과:")
inorder_traversal(root)
```

# 출력 결과

```
이진 트리의 중위 순회 결과:
4 2 5 1 3
```

- 중위 순회는 왼쪽 서브트리 → 현재 노드 → 오른쪽 서브트리의 순서로 노드 방문
- 이 방식은 이진 트리의 노드를 정렬된 순서로 방문하고자 할 때 유용