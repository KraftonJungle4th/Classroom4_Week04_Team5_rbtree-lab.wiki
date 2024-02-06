# 개요
크래프톤 정글 4기 4주차 5조의 공부 기록용 위키에 오신 것을 환영합니다!

이 위키는 정글 커리큘럼의 4주차에 진행되는 학습 내용을 저희 조의 코어타임 회의 시간 동안 발언된 내용을 요약하여 기술합니다.

# 공부 키워드
이번 주차에서 다룰 공부 키워드는 아래와 같습니다.

* 파이썬과 다른 C언어 특성들 (키워드)
  * 선언(declaration)과 정의(definition)의 개념 (.h파일, .c파일)
  * 전방 선언(forward declaration)
  * static, extern의 개념
  * enum, union 개념
  * 컴파일과 링크를 통해 실행 파일이 만들어지는 과정 (간략하게 개념만 정리)
  * 가변인자 (va_start, va_end)
  * 전처리 명령어(#define, #include, #typedef 등등)
  * list iteration (C++ STL의 개념인데, Pintos에도 유사하게 쓰이고 있음)
  * bit 연산자
* 가상화
* GCC (GNU Compiler Collection)
* 레드 블랙 트리의 삽입/삭제
  * 균형 이진 탐색 트리
  * 이진 탐색 트리
* 포인터
  * 배열의 개념 (배열도 포인터와 유사한 개념으로 이해)
  * 포인터의 연산
  * Call By Value, Call By Reference의 개념
  * 메모리 누수
  * 동적 메모리 할당
  * malloc, calloc, realloc, free
  * 예시 코드
   ```
   void** ptr = 0x00000000FFFF8392; // 예시로 든 값
   char* name = (char*) *ptr;
   printf("%s", name);
   void** ptr2 = 0x00000000FFFF3821; // 예시로 든 값
   int64_t* number = (int64_t*) *ptr2;
   printf("%llx", *number);
   ```

# 목차
이 위키에는 다음 페이지가 포함됩니다:

* [Home](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki) - 현재 페이지
* [레드-블랙 트리](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC-(Red%E2%80%90Black-Tree))
  * [이진 트리 (Binary Trees)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%9D%B4%EC%A7%84-%ED%8A%B8%EB%A6%AC-(Binary-Trees))
  * [이진 탐색 트리 (Binary Search Trees, BST)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%9D%B4%EC%A7%84-%ED%83%90%EC%83%89-%ED%8A%B8%EB%A6%AC-(Binary-Search-Trees,-BST))
  * [트리의 균형 (Balancing of Trees)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%ED%8A%B8%EB%A6%AC%EC%9D%98-%EA%B7%A0%ED%98%95-(Balancing-of-Trees))
  * [균형 이진 트리의 종류](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EA%B7%A0%ED%98%95-%EC%9D%B4%EC%A7%84-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%A2%85%EB%A5%98)
  * [재귀 (Recursion)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%9E%AC%EA%B7%80-(Recursion))
  * [회전 (Rotations)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%ED%9A%8C%EC%A0%84-(Rotations))
  * [그래프 이론 (Graph Theory)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EA%B7%B8%EB%9E%98%ED%94%84-%EC%9D%B4%EB%A1%A0-(Graph-Theory))
  * [색깔을 이용한 규칙 (Coloring Rules)](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EC%83%89%EA%B9%94%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EA%B7%9C%EC%B9%99-(Coloring-Rules))
* [레드-블랙 트리의 삽입](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%BD%EC%9E%85)
* [레드-블랙 트리의 삭제](https://github.com/KraftonJungle4th/Classroom4_Week04_Team5_rbtree-lab/wiki/%EB%A0%88%EB%93%9C%E2%80%90%EB%B8%94%EB%9E%99-%ED%8A%B8%EB%A6%AC%EC%9D%98-%EC%82%AD%EC%A0%9C)