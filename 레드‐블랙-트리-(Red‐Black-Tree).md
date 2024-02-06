# Red-Black Tree

## 개요

- 균형 이진 탐색 트리의 한 종류로, 각 노드가 빨간색이나 검은색의 속성을 갖는 특징이 있음
- 다양한 언어의 표준 라이브러리에서 맵, 세트 등의 자료 구조를 구현하는 데 사용
  - 예를 들어, C++의 STL(Standard Template Library)에서 `map`, `set`, `multimap`, `multiset` 등

## 사전 지식

### [이진 트리 (Binary Trees)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%9D%B4%EC%A7%84-%ED%8A%B8%EB%A6%AC-(Binary-Trees))

이진 트리의 기본 구조와 특성(각 노드가 최대 두 개의 자식 노드를 가지는 특성)을 이해해야 함

### [이진 탐색 트리 (Binary Search Trees, BST)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%9D%B4%EC%A7%84-%ED%83%90%EC%83%89-%ED%8A%B8%EB%A6%AC-(Binary-Search-Trees,-BST))

이진 탐색 트리의 기본적인 원리와 속성(왼쪽 자식 노드 < 부모 노드 < 오른쪽 자식 노드)을 알아야 함. Red-Black Tree는 이진 탐색 트리의 한 종류로, 탐색, 삽입, 삭제 등의 연산을 효율적으로 수행

### [트리의 균형 (Balancing of Trees)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%ED%8A%B8%EB%A6%AC%EC%9D%98-%EA%B7%A0%ED%98%95-(Balancing-of-Trees))

트리의 균형을 유지하는 이유와 중요성을 이해해야 함. 특히, 균형 이진 트리(Balanced Binary Trees)와 이들이 검색, 삽입, 삭제 작업의 효율성을 어떻게 향상 시키는지 알아야 함

### [균형 이진 트리의 종류](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EA%B7%A0%ED%98%95-%EC%9D%B4%EC%A7%84-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%A2%85%EB%A5%98)

AVL 트리와 같은 다른 균형 이진 트리의 기본 개념과, 이들과 Red-Black Tree와의 차이점을 이해해야 함

### [재귀 (Recursion)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%9E%AC%EA%B7%80-(Recursion))

Red-Black Tree에서 삽입, 삭제 등의 연산을 구현할 때 재귀적 방법을 많이 사용하므로 재귀에 대한 이해가 필요

### [회전 (Rotations)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%ED%9A%8C%EC%A0%84-(Rotations))

트리의 균형을 유지하기 위해 수행되는 LL, RR, LR, RL 회전과 같은 기본적인 트리 회전 작업에 대한 이해 필요

### [그래프 이론 (Graph Theory)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EA%B7%B8%EB%9E%98%ED%94%84-%EC%9D%B4%EB%A1%A0-(Graph-Theory))

Red-Black Tree와 같은 자료구조는 그래프 이론의 일부 개념을 바탕으로 함. 특히, 트리가 그래프의 한 종류임을 이해하는 것이 중요

### [색깔을 이용한 규칙 (Coloring Rules)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%83%89%EA%B9%94%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EA%B7%9C%EC%B9%99-(Coloring-Rules))

Red-Black Tree의 핵심은 노드의 색깔(빨간색 또는 검은색)을 이용해 트리의 균형을 유지하는 규칙. 이러한 색깔 규칙과 이들이 트리의 속성에 어떻게 영향을 미치는지 이해 필요

## 특징

이 구조는 다음과 같은 성질을 유지함으로써 균형 상태를 유지

1. **노드는 빨간색 또는 검은색**
2. **루트 노드는 검은색**
3. **모든 리프(NIL) 노드는 검은색**
4. **빨간색 노드의 자식 노드들은 모두 검은색 (즉, 빨간색 노드가 연속으로 나타나지 않음)**
5. **루트에서 리프 노드까지 모든 경로에는 같은 수의 검은색 노드가 있음**

- 이러한 성질은 삽입, 삭제, 검색 작업을 최악의 경우에도 O(log n) 시간 안에 수행할 수 있도록 함
- 이는 트리가 한쪽으로 치우치지 않고 균형을 유지하기 때문

## [삽입](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%BD%EC%9E%85)과 [삭제](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%AD%EC%A0%9C)

- **[삽입](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%BD%EC%9E%85)과 [삭제](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%AD%EC%A0%9C)** 작업 시에 트리 균형을 유지하기 위해 회전(rotation)과 색깔 변경(color flipping) 작업이 필요할 수 있음.
- 이러한 작업을 통해 위의 5가지 성질을 만족시키며 트리의 균형을 조정
  - **[삽입](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%BD%EC%9E%85)**: 새로운 노드는 항상 빨간색으로 삽입. 이후, 트리의 성질을 유지하기 위해 필요에 따라 색 변경이나 회전 수행
  - **[삭제](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%AD%EC%A0%9C)**: 삭제된 노드의 자리를 대체하는 노드에 따라 트리의 성질을 유지하기 위한 조정이 이루어짐